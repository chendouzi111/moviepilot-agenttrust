# 部署说明（AgentTrust 插件）

## 1. 前置条件

- MoviePilot v3（`system_version >= 3.0.0`，本项目在 v3.3.7 验证），Web 智能体可用。
- 如果要用微信订阅消息：微信小程序 AppID / AppSecret、订阅消息模板 ID。
- 可选：`PTSiteSignIn`（站点签到）、`PTDepilerMp`（保号查询）。

## 2. 安装插件

### 2.1 配置本地插件仓库

MoviePilot 的 `config/app.env`：

```env
PLUGIN_LOCAL_REPO_PATHS='/config/local-plugins'
```

### 2.2 复制插件文件

```bash
git clone https://github.com/chendouzi111/moviepilot-agenttrust.git
cp moviepilot-agenttrust/package.v3.json moviepilot-agenttrust/plugins.v3 /path/to/moviepilot/config/local-plugins/ --recursive
```

目标目录结构：

```text
/config/local-plugins/
├─ package.v3.json
└─ plugins.v3/agenttrust/
   ├─ __init__.py
   └─ agenttrust.png
```

### 2.3 安装 / 重装

在 MoviePilot 界面「插件 → 本地插件」安装 **智能体授信（AgentTrust）**，或者：

```bash
curl -s "http://127.0.0.1:3000/api/v1/plugin/install/AgentTrust?force=true" \
  -H "X-API-KEY: <API_TOKEN>"
```

`API_TOKEN` 在 MoviePilot 的 `config/app.env`。如果返回「插件变更正忙」，等几秒重试。

## 3. 配置插件

在 MoviePilot「插件 → 智能体授信」中设置并保存：

| 配置项 | 说明 |
| --- | --- |
| 启用插件 | 打开后授信名单生效 |
| 授信用户 | 多选 MoviePilot 用户；被勾选的普通用户可使用智能体与订阅/下载管理；`super_user` 始终可用 |
| 微信小程序 AppID | 用于 `jscode2session` 与订阅消息；留空则不推送 |
| 微信小程序 AppSecret | 仅保存在插件配置中，不要泄露 |
| 订阅消息模板 ID | 微信公众平台申请的模板 ID |
| 跳转版本 | `developer` / `trial`（体验版）/ `formal`（正式版） |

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
    "wechat_state": "trial"
  }'
```

查看配置：

```bash
curl -s "http://127.0.0.1:3000/api/v1/plugin/AgentTrust" -H "X-API-KEY: <API_TOKEN>"
```

### 3.1 订阅消息模板字段

插件发送时使用 `thing1` 片名、`thing2` 演员、`character_string4` 评分、`time6` 时间、`thing5` 备注。若你的模板键名不同，修改 `plugins.v3/agenttrust/__init__.py` 中 `_wx_prepare_payload`。

模板申请步骤见配套小程序仓库的部署文档；模板 ID 需同时填在插件配置与小程序 `utils/config.js` 的 `subscribeTemplateId`。

## 4. 可选社区插件

| 插件 | 安装后获得的能力 | 未安装时 |
| --- | --- | --- |
| `PTSiteSignIn`（PT站点签到，qingyukb，≥3.x） | 「站点签到」：`/site/signin/*` 调用其 `run_sign_in(False)` 并读取 `latest` 结果 | 接口返回「未找到已安装的站点签到插件」 |
| `PTDepilerMp`（PT 站点保号状态，zyt0339，≥1.38.x，[仓库](https://github.com/zyt0339/MoviePilot-Plugins)） | 「保号查询」：`/site/keep/*` 现场刷新站点数据并复用其 `app.plugins.ptdepilermp.rules` 规则计算缺口 | 接口提示需要安装保号插件 |

在 MoviePilot 插件市场安装并启用即可，AgentTrust 会在运行时从插件管理器获取它们的实例 / 规则。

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
- 在小程序「功能 → 站点 / 系统」里点开卡片确认数据正常。

## 6. 排查

| 现象 | 原因 / 处理 |
| --- | --- |
| MP 面板打开插件配置提示「插件配置加载失败，请稍后重试」 | 之前调用过 `POST /api/v1/plugin/instance/{id}/enabled` 停用了插件（会卸载实例）。用 `/admin/plugin/toggle?id=<id>&enabled=1` 或 MP 面板重新启用；不要再使用 `instance/{id}/enabled` |
| 插件列表显示已启用但停用不生效 | 使用本插件的 `/admin/plugin/toggle`（改配置 `enabled` 位并回读校验）；列表状态读取 `state` 字段 |
| 重装提示「插件变更正忙」 | 稍等几秒再 `install?force=true` |
| `/site/keep/*` 提示需要保号插件 | 安装并启用 `PTDepilerMp`，确认 MoviePilot 已加载该插件 |
| `/site/signin/*` 提示未找到插件 | 安装并启用 `PTSiteSignIn` |
| 推送失败 43101 | 用户额度为 0：在小程序点 🔔 或任意处补充授权，并勾选「总是保持以上选择」 |
| 推送报 40001 / 42001 | access_token 失效，插件会自动刷新并重试一次 |
| 修改插件后没生效 | 同步更新 `plugin_version` 与 `package.v3.json` 后 `install?force=true` 重装 |

详细接口与响应字段见 [api.md](api.md)。
