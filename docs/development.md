# 插件二次开发指南

## 目录约定

- 仓库根目录就是 MoviePilot 本地插件仓库的一份内容：
  - `package.v3.json`：插件包元数据（`AgentTrust` 名称、描述、标签、版本、图标、`level`、`system_version`、`history`）。
  - `plugins.v3/agenttrust/__init__.py`：`AgentTrust` 插件本体（类属性、配置表单 `get_form`、详情页 `get_page`、接口 `get_api`、后台服务 `get_service` 等）。
  - `plugins.v3/agenttrust/agenttrust.png`：256×256 图标（由 `assets/logo.svg` 渲染导出）。
- 配套小程序在独立仓库：[chendouzi111/moviepilot-agent-miniapp](https://github.com/chendouzi111/moviepilot-agent-miniapp)。

## 修改与重载流程

1. 修改 `plugins.v3/agenttrust/__init__.py`；
2. 同步更新：
   - 类属性 `plugin_version`（例：`1.4.1` → `1.4.2`）
   - `package.v3.json` 的 `AgentTrust.version`
   - `package.v3.json` 的 `history` 追加一条说明
   - `CHANGELOG.md`
3. 语法检查：

   ```bash
   python3 -m py_compile plugins.v3/agenttrust/__init__.py
   ```

4. 复制到 MoviePilot 本地插件仓库（`config/local-plugins/`）后热重载：

   ```bash
   cp package.v3.json plugins.v3 /path/to/moviepilot/config/local-plugins/ --recursive
   curl -s "http://127.0.0.1:3000/api/v1/plugin/install/AgentTrust?force=true" \
     -H "X-API-KEY: <API_TOKEN>"
   ```

   如果提示「插件变更正忙：Plugin load 已执行 ... 拒绝安装」，等几秒重试。重载不会清除插件配置与数据。

5. 验证：用管理员 JWT 调 `/admin/system`、`/site/status`、`/admin/plugins`；用普通用户验证 `/check`；必要时查看 MoviePilot 日志 `docker logs <moviepilot 容器>`。

## 插件实现约定

### 插件规范

- 继承 `app.plugins._PluginBase`；`auth_level = 1`、`plugin_label = "工具,微信,直连"`、`plugin_config_prefix = "agenttrust_"`。
- `get_api()` 返回路由清单；MoviePilot 会自动把插件接口挂到 `/api/v1/plugin/AgentTrust/<path>`，并处理 `auth: "apikey"` / `"bear"`。
- `get_form()` 返回 Vuetify JSON 表单；`get_page()` 返回详情页组件。
- 配置保存通过 `config.get(...)`；持久数据用 `self.save_data` / `self.get_data`（存于 MoviePilot 插件数据，升级代码不丢）。
- 调本机 MoviePilot API 用 `_mp_api(method, path, ...)`，内部走 `http://127.0.0.1:3000` 并附带 `X-API-KEY`。

### 启停插件（重要）

启用 / 停用**必须**走插件配置的 `enabled` 位：

1. `GET /api/v1/plugin/{id}` 取完整配置；
2. 只修改 `enabled` 字段后 `PUT /api/v1/plugin/{id}`；
3. 回读 `GET /api/v1/plugin/{id}` 校验是否生效；如果实例未加载（`is_enabled` 为 false）先启用实例；
4. 列表中的启用状态读取插件对象的 `state` 字段（`is_enabled` 仅表示实例是否加载）；`enabled` 为 true 但 `instance_loaded` 为 false 是正常组合。

**不要**调用 `POST /api/v1/plugin/instance/{id}/enabled`：它会卸载插件实例，之后 MP 面板的 `/api/v1/plugin/form/{id}` 404 → 前端弹「插件配置加载失败，请稍后重试」。这是历史 bug 的根因。

禁止停用 AgentTrust 自身；`POST /admin/plugin/toggle?id=AgentTrust&enabled=0` 会被拒绝。

### 后台任务

- **站点签到**：`selfservice.signin_start()` 用进程内锁启动守护线程，遍历 MoviePilot 站点管理中所有启用站点；签到核心在 `deps/ptsignin_core/`（HTTP 优先，必要时本机 Playwright）。结果写入 `/config/agenttrust-signin-result.json`，`/site/signin/result` 读取最近结果与运行状态，重启后仍可查看。
- **站点刷新 / 保号现场查询**：使用模块级 job 字典 + 锁（`_SITE_JOB_LOCK` / `_KEEP_JOB_LOCK`），接口是「start + result」两段式；结果仅在内存中，重启后清空。
- **定时自动签到**：`get_service()` 注册 `AgentTrust.AutoSignIn`（30 秒间隔），`auto_signin_tick()` 按配置的 cron 日期/时间触发 `selfservice.signin_start(False)` 并去重；`get_data("auto_signin_result")` 保存最近触发结果。

### 内置能力与可选复用

- **站点签到**：完全使用内置 `deps/ptsignin_core/`，不读取 `PTSiteSignIn` 插件实例或配置；`resolve_rule` 使用内置站点规则，`http_sign_auto` / `playwright_sign` 执行签到。
- **保号查询**：规则在 `deps/ptdepiler_rules/`；`_depiler_plugin()` 仅作为可选优化，如果 MoviePilot 已加载 `PTDepilerMp` 实例则复用其规则/快照，否则使用 `selfservice.live_keep_query()` / `snapshot_keep_query()` 自给计算，不要求安装该插件。

### 站点与系统 API

- 站点列表/数据：`GET /api/v1/site/?page=1&count=100` 等 MP 接口（插件内部可访问完整权限）。
- 插件列表：`GET /api/v1/plugin/?state=installed&page=1&count=100` 分页遍历并过滤 `installed`，再按 `plugin_name/id` 排序。
- 系统摘要：并发请求 `/api/v1/dashboard/{system,cpu,memory,storage,statistic}` 与 `/api/v1/plugin/runtime`，用 `ThreadPoolExecutor` 减少串行等待。

### 微信订阅消息

- 获取 `access_token` 缓存 7200s（提前 60s 刷新）；`40001` / `42001` 自动强制刷新并重试一次。
- 模板字段映射在 `_wx_prepare_payload`：`thing1` 片名、`thing2` 演员（≤20 字）、`character_string4` 评分、`time6` 时间（北京时间）、`thing5` 备注。
- `_wx_push_pending` 扫描 outbox 的订阅成功 / 下载开始 / 入库完成事件；发送成功扣额度；43101 记日志停止向该用户发送。
- 额度按用户名存于插件数据，单人上限 200。

### 授信与安全

- `/check`、`/notifications`、`/wx/*` 用 `auth: "bear"`。
- 管理接口（`/site/*`、`/admin/*`、`/net/check`）在函数开头 `if not self._is_admin(payload): return {"success": False, "message": "暂不可用"}`。
- 不要在小程序端或日志中输出 API_TOKEN、AppSecret。

### 网络检测

`/net/check` 直连失败时会尝试本机代理 `http://172.17.0.1:7890`（Docker 桥接网关卡上的 Clash 代理）并标注 `via: "代理"`；如果你的环境代理地址不同，请调整 `api_net_check` 中的 `proxy_url`。
