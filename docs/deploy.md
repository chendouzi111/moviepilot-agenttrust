# 部署说明（AgentTrust / 微信直连标准版）

## 1. 前置条件

- MoviePilot v3（`system_version >= 3.0.0`，本项目在 v3.3.7 验证），Web 智能体可用。
- 小程序需能通过 HTTPS 访问 MoviePilot（自己的反向代理/公网服务器，或使用「微信直连网关版」的阿里云 ESA）。
- 如果要用微信订阅消息：微信小程序 AppID / AppSecret、订阅消息模板 ID。
- **不需要安装任何第三方签到/保号插件**：站点签到核心与保号规则已内置在插件 `deps/` 中。若 MoviePilot 环境提供 Playwright，可在遇到安全验证页时尝试本机浏览器；没有也不影响普通 HTTP 签到。

## 2. 安装插件

### 2.1 通过插件市场索引（推荐）

MoviePilot 插件市场源添加 `https://github.com/chendouzi111/MoviePilot-Plugins`，搜索「微信直连标准版」安装 `AgentTrust` 2.2.0。

### 2.2 本地插件仓库安装

MoviePilot 的 `config/app.env`：

```env
PLUGIN_LOCAL_REPO_PATHS='/config/local-plugins'
```

```bash
git clone https://github.com/chendouzi111/moviepilot-agenttrust.git
cp -r moviepilot-agenttrust/plugins.v3/agenttrust /path/to/moviepilot/config/local-plugins/plugins.v3/
# 将 moviepilot-agenttrust/package.v3.json 的 AgentTrust 条目合并进本地 package.v3.json
```

在 MoviePilot 界面安装/重载，或：

```bash
curl -s "http://127.0.0.1:3000/api/v1/plugin/install/AgentTrust?force=true" \
  -H "X-API-KEY: <API_TOKEN>"
```

`API_TOKEN` 在 MoviePilot 的 `config/app.env`。如果返回「插件变更正忙」，等几秒重试。

## 3. 配置插件

在 MoviePilot「插件 → 微信直连标准版」中设置并保存：

| 配置项 | 说明 |
| --- | --- |
| 启用插件 | 打开后授信名单与后台服务生效 |
| 授信用户 | 多选 MoviePilot 用户；被勾选的普通用户可使用智能体与管理卡片；`super_user` 始终可用 |
| 微信小程序 AppID | 用于 `jscode2session` 与订阅消息；留空则不推送 |
| 微信小程序 AppSecret | 仅保存在插件配置中，不要泄露 |
| 订阅消息模板 ID | 微信公众平台申请的模板 ID |
| 跳转版本 | `developer` / `trial`（体验版）/ `formal`（正式版） |
| 定时自动站点签到 | 开关；开启后按日期/时间执行 |
| 自动签到日期 | `YYYY-MM-DD`，留空=每天 |
| 自动签到时间 | `HH:MM`，默认 `08:00`；保存后自动转换为 cron 表达式 |

API 方式（注意提交完整配置键）：

```bash
curl -s -X PUT "http://127.0.0.1:3000/api/v1/plugin/AgentTrust" \
  -H "X-API-KEY: <API_TOKEN>" -H "Content-Type: application/json" \
  -d '{
    "enabled": true,
    "trusted_users": ["family_user"],
    "wechat_appid": "wx...",
    "wechat_appsecret": "...",
    "wechat_template_id": "...",
    "wechat_state": "trial",
    "auto_signin_enabled": true,
    "auto_signin_date": "",
    "auto_signin_time": "08:00"
  }'
```

### 3.1 订阅消息模板字段

插件发送时使用 `thing1` 片名、`thing2` 演员、`character_string4` 评分、`time6` 时间、`thing5` 备注。若你的模板键名不同，修改 `plugins.v3/agenttrust/__init__.py` 中 `_wx_prepare_payload`。

模板 ID 需同时填在插件配置与小程序 `utils/config.js` 的 `subscribeTemplateId`。

## 4. 内置能力（无需第三方插件）

| 能力 | 实现 | 说明 |
| --- | --- | --- |
| 站点签到 | `deps/ptsignin_core/` + `selfservice.py` | 自动遍历所有启用的 MoviePilot 站点；HTTP 优先，遇到验证码/安全验证时尝试本机 Playwright；结果写入 `/config/agenttrust-signin-result.json` |
| 定时自动签到 | 插件后台服务 `AgentTrust.AutoSignIn` | 每 30 秒检查 cron 计划，到点触发并去重；插件页显示计划与最近结果 |
| 保号查询 | `deps/ptdepiler_rules/` + `selfservice.py` | 内置 PT 站点保号规则；若 MoviePilot 已加载 `PTDepilerMp` 实例则优先复用其规则/快照，否则使用内置规则自给计算 |

> 不需要安装 `PTSiteSignIn` / `PTDepilerMp`。若站点本身启用了 Cloudflare/Turnstile 等安全验证，纯 HTTP 可能无法完成，需要本机 Playwright 或站点侧放行；这属于站点防护，不是插件依赖问题。

## 5. 验证

```bash
# apikey 查询授信名单
curl -s "http://127.0.0.1:3000/api/v1/plugin/AgentTrust/trusted" -H "X-API-KEY: <API_TOKEN>"

# 登录拿 JWT（用户名密码为 MoviePilot 账号）
curl -s -X POST "http://127.0.0.1:3000/api/v1/login/access-token" \
  -d "username=<user>&password=<pass>"
```

- 管理员 JWT 调 `/check` 应返回 `allowed: true`；普通用户未授信时 `allowed: false`。
- 管理员 JWT 调 `/admin/system` 和 `/site/status` 应返回数据；普通用户应返回「暂不可用」。
- 管理员 JWT 调 `POST /api/v1/plugin/AgentTrust/site/signin/start` 后轮询 `/site/signin/result`，应看到每个启用站点的结果。
- 在小程序「功能 → 站点 / 系统」里点开卡片确认数据正常。

## 6. 排查

| 现象 | 原因 / 处理 |
| --- | --- |
| MP 面板打开插件配置提示「插件配置加载失败，请稍后重试」 | 之前调用过 `POST /api/v1/plugin/instance/{id}/enabled` 停用了插件（会卸载实例）。用 `/admin/plugin/toggle?id=<id>&enabled=1` 或 MP 面板重新启用；不要再使用 `instance/{id}/enabled` |
| 插件列表显示已启用但停用不生效 | 使用本插件的 `/admin/plugin/toggle`（改配置 `enabled` 位并回读校验）；列表状态读取 `state` 字段 |
| 重装提示「插件变更正忙」 | 稍等几秒再 `install?force=true` |
| 站点签到某个站点失败 | 查看 `/site/signin/result` 的 `message`；常见为站点 Cookie 失效、站点安全验证页（Cloudflare/Turnstile）或站点没有签到入口；可先在 MoviePilot 站点管理更新 Cookie/测试连接 |
| 定时签到没有触发 | 检查插件页是否开启「定时自动站点签到」、日期/时间格式是否正确；详情页会显示当前 cron 计划与最近触发结果 |
| 推送失败 43101 | 用户额度为 0：在小程序点 🔔 或任意处补充授权，并勾选「总是保持以上选择」 |
| 推送报 40001 / 42001 | access_token 失效，插件会自动刷新并重试一次 |
| 修改插件后没生效 | 同步更新 `plugin_version` 与 `package.v3.json` 后 `install?force=true` 重装 |

详细接口与响应字段见 [api.md](api.md)。
