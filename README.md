<p align="center">
  <img src="assets/banner.svg" alt="AgentTrust 智能体授信" width="100%">
</p>

<h1 align="center">AgentTrust · 智能体授信</h1>

<p align="center">
  MoviePilot v3 插件：授信名单 · 通知聚合 · 微信订阅消息推送 · 站点 / 插件 / 系统管理
</p>

<p align="center">
  <img src="assets/icon.png" width="88" alt="AgentTrust logo">
</p>

<p align="center">
  <a href="#功能特性">功能特性</a> ·
  <a href="#依赖声明">依赖声明</a> ·
  <a href="#安装">安装</a> ·
  <a href="#配置">配置</a> ·
  <a href="docs/api.md">接口文档</a> ·
  <a href="docs/deploy.md">部署说明</a> ·
  <a href="https://github.com/chendouzi111/moviepilot-agent-miniapp">小程序仓库 ↗</a>
</p>

---

> ## ⚠️ 已停更（2026-12-23）
>
> 本项目是早期的**直连版**插件（AgentTrust）：配合直连版小程序使用，需要 NAS 有公网 IP / 域名（或内网穿透）。
>
> 新项目已迁移到**共享版**：
> - 共享小程序：[chendouzi111/moviepilot-relay-miniapp](https://github.com/chendouzi111/moviepilot-relay-miniapp)
> - 配套插件 + 中转网关：[chendouzi111/moviepilot-agenttrust-relay](https://github.com/chendouzi111/moviepilot-agenttrust-relay)
>
> 新方案下普通用户**无需公网 IP、无需域名**，NAS 插件主动出站连接中转服务器，即可用小程序访问家里的 MoviePilot。本仓库仅保留历史代码，不再更新。

## 这是什么？

> 共享版配套插件 `AgentTrustRelay`（微信互联中转）已迁移到独立仓库：[chendouzi111/moviepilot-agenttrust-relay](https://github.com/chendouzi111/moviepilot-agenttrust-relay)。本仓库只保留直连版 `AgentTrust` 的历史代码。

**AgentTrust（智能体授信）** 是给 [MoviePilot v3](https://github.com/jxxghp/MoviePilot) 用的一个本地插件，为配套的微信小程序 [moviepilot-agent-miniapp](https://github.com/chendouzi111/moviepilot-agent-miniapp) 提供扩展接口：

- **授信名单**：只有被管理员加入「授信用户」的普通账号才能使用智能体；MoviePilot 超级管理员（`super_user`）自动放行。名单在插件里维护，不改 MP 的用户权限系统。
- **通知聚合**：把「订阅成功 / 开始下载 / 入库完成」消息按登录用户聚合，带海报、评分、主演等信息，供小程序展示通知气泡。
- **微信订阅消息推送**：绑定小程序 openid、按用户记录授权额度（上限 50）、后台扫描 outbox 事件并通过微信订阅消息推送；失败自动刷新 access_token 重试。
- **站点管理（仅管理员）**：站点状态与账号数据、站点签到（自给自足：优先复用已加载的 PTSiteSignIn，否则本地自建实例直接执行）、站点刷新、保号现场查询（内置 PTDepilerMp 规则副本，无需安装 PTDepilerMp）、GitHub 网络检测。
- **插件与系统管理（仅管理员）**：已安装插件列表、启用 / 停用（配置 `enabled` 位，不卸载实例）、重载、系统状态摘要（版本 / 运行时长 / CPU / 内存 / 存储 / 本月入库 / 插件运行时）。

> 所有扩展接口只返回数据给小程序，不提供独立网页；对 MoviePilot 面板的已有功能不做侵入式修改。

## 功能特性

### 权限模型

| 角色 | 判定 | 说明 |
| --- | --- | --- |
| 管理员 | MoviePilot `super_user` | 自动放行智能体；可调用所有 `/site/*`、`/admin/*`、`/net/check` 接口 |
| 授信用户 | 插件配置 `trusted_users` | 可使用智能体与订阅 / 下载管理；不能调用管理员接口 |
| 普通用户 | 其他登录用户 | `/check` 返回 `allowed: false` |

### 后台服务

- `wx_push_pending`：后台扫描 MoviePilot outbox 的订阅成功 / 下载开始 / 入库完成事件，匹配用户 → 扣减额度 → 调用微信 `subscribeMessage.send`（`miniprogram_state` 可配置 `developer` / `trial` / `formal`，跳转 `pages/chat/chat`）。
- 插件启停接口走配置 `enabled` 位并回读校验，**不会**调用 `instance/{id}/enabled` 卸载插件实例；同时禁止停用 AgentTrust 自身。

## 依赖声明

| 依赖 | 是否需要 | 说明 |
| --- | --- | --- |
| **MoviePilot v3** | 必需 | `system_version >= 3.0.0`，本项目在 v3.3.7 验证；依赖其插件运行时、WebAgent、站点 / 插件 / 系统 API |
| **AgentTrust 自身** | 必需 | 本仓库，v1.5.0 |
| **PTSiteSignIn（PT 站点签到）** | 可选（已内置自给执行） | 社区插件（qingyukb，≥3.x）。已加载时优先复用其实例；否则 AgentTrust 本地构造 `PTSiteSignIn` 实例并执行 `run_sign_in`，并读取其签到配置（broadless/站点规则） |
| **PTDepilerMp（PT 站点保号状态）** | 不需要 | 规则模块（`rules.py`）与 258 个站点规则副本已内置于 `plugins.v3/agenttrust/deps/ptdepiler_rules/`，保号查询不依赖该插件是否安装 |
| 微信小程序 AppID / AppSecret / 订阅消息模板 | 可选（仅推送） | 在插件配置中填写；留空则 `push_ready=false`，不影响其余功能 |
| 配套微信小程序 | 可选的调用方 | [chendouzi111/moviepilot-agent-miniapp](https://github.com/chendouzi111/moviepilot-agent-miniapp)；插件接口本身可被任意客户端调用 |

**不需要**其它第三方 MoviePilot 插件：站点状态 / 站点刷新 / 网络检测、插件管理、系统状态均直接调用 MoviePilot 核心 API。

## 安装

### 1. 放到本地插件仓库

MoviePilot 的 `config/app.env` 设置本地插件仓库路径：

```env
PLUGIN_LOCAL_REPO_PATHS='/config/local-plugins'
```

把**本仓库根目录**下的 `package.v3.json` 与 `plugins.v3/` 复制到 `config/local-plugins/`（对应容器内 `/config/local-plugins`）：

```text
/config/local-plugins/
├─ package.v3.json
└─ plugins.v3/agenttrust/
   ├─ __init__.py
   └─ agenttrust.png
```

也可以直接：

```bash
git clone https://github.com/chendouzi111/moviepilot-agenttrust.git
cp moviepilot-agenttrust/package.v3.json moviepilot-agenttrust/plugins.v3 /path/to/moviepilot/config/local-plugins/ --recursive
```

### 2. 安装 / 重装

在 MoviePilot 界面「插件 → 本地插件」安装 **智能体授信（AgentTrust）**，或者用 API（`API_TOKEN` 在 `config/app.env`）：

```bash
curl -s "http://127.0.0.1:3000/api/v1/plugin/install/AgentTrust?force=true" \
  -H "X-API-KEY: <API_TOKEN>"
```

提示「插件变更正忙」时等几秒后重试 `force=true`。

## 配置

在 MoviePilot「插件 → 智能体授信」中设置：

| 配置项 | 说明 |
| --- | --- |
| 启用插件 | 打开后授信名单生效；关闭后普通用户不再放行（`super_user` 仍 `allowed: true`，`/check` 同时返回 `enabled` 字段） |
| 授信用户 | 多选 MoviePilot 用户；被勾选的普通用户可使用智能体与订阅 / 下载管理；`super_user` 始终可用 |
| 微信小程序 AppID | 用于 `jscode2session` 与订阅消息；留空不推送 |
| 微信小程序 AppSecret | 仅保存在插件配置中，不要提交到 git 或写入客户端 |
| 订阅消息模板 ID | 微信公众平台申请的模板 ID，字段要求见下 |
| 跳转版本 | `developer` / `trial`（体验版）/ `formal`（正式版） |

等价 API：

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

> 查询当前配置可用 `GET /api/v1/plugin/AgentTrust`（apikey / 管理员登录态）；修改时务必提交**完整**配置键（不要只传一个字段，否则其余字段会被重置为默认值）。

### 订阅消息模板字段

插件调用 `subscribeMessage.send` 时使用以下字段；若你申请的模板键名不同，请调整 `plugins.v3/agenttrust/__init__.py` 中 `_wx_prepare_payload` 的字段名：

| 字段 | 类型 | 内容 |
| --- | --- | --- |
| `thing1` | thing | 名称（片名） |
| `thing2` | thing | 演员（最多 3 位，≤20 字） |
| `character_string4` | character_string | 评分（如 `8.9`，无评分 `N/A`） |
| `time6` | time | 通知时间（北京时间 `YYYY年MM月DD日 HH:MM`） |
| `thing5` | thing | 备注（订阅成功 / 开始下载 / 入库完成） |

绑定与额度流程（通常由小程序自动调用）：

1. 小程序 `wx.login()` 拿 `code` → `POST /api/v1/plugin/AgentTrust/wx/bind {"code":"..."}`，插件用 AppID/AppSecret 调 `jscode2session` 存 `username → openid`。
2. 用户每次允许订阅消息授权 → 小程序 `POST /api/v1/plugin/AgentTrust/wx/quota {"count":1}`，额度累加（单人上限 50）。
3. 后台扫描 outbox → 推送并扣减额度；微信返回 `43101`（无额度）时停止向该用户发送并记录。

## 接口文档

完整接口、请求参数与响应字段见 [docs/api.md](docs/api.md)。路由统一前缀 `/api/v1/plugin/AgentTrust`，共 19 个接口：

- 用户侧：`/trusted`、`/check`、`/notifications`、`/wx/bind`、`/wx/quota`、`/wx/status`
- 站点管理（管理员）：`/site/status`、`/site/signin/start|result`、`/site/refresh/start|result`、`/site/keep/start|result`
- 系统管理（管理员）：`/admin/plugins`、`/admin/plugin/toggle`、`/admin/plugin/reload`、`/admin/system`
- 网络：`/net/check`

后台任务统一采用 **start + result 轮询**：`POST .../start` 立即返回 `running: true`，客户端每 1.5 秒 `GET .../result`，`running: false` 展示结果。

## 目录结构

```text
.
├─ README.md
├─ LICENSE
├─ CHANGELOG.md
├─ package.v3.json                 # 插件包元数据（名称 / 版本 / history）
├─ assets/                         # 生成素材：banner / logo / icon
├─ docs/
│  ├─ api.md                       # 插件接口完整说明
│  ├─ deploy.md                    # 安装、配置、可选插件、排查
│  └─ development.md               # 插件二次开发与版本升级
├─ plugins.v3/agenttrust/
│  ├─ __init__.py                  # AgentTrust 插件本体（单机直连版）
│  └─ agenttrust.png               # 256×256 插件图标
```

## 常见问题

- **在小程序停用插件后，MP 面板提示「插件配置加载失败，请稍后重试」**：之前调用了 `POST /api/v1/plugin/instance/{id}/enabled`，会卸载插件实例。请使用 `/admin/plugin/toggle`（配置 `enabled` 位并回读校验）或 MP 面板的启用开关恢复；不要直接调用 `instance/{id}/enabled`。
- **插件列表里“已启用”但点停用没生效**：旧实现读错字段 / 用错接口；`/admin/plugins` 现在返回 `enabled`（配置位）、`is_local`、`has_update`、`instance_loaded`，启停后回读校验。
- **`/site/keep/*`**：内置规则可用，无需另装 PTDepilerMp；首次调用 `/site/keep/result` 若没有缓存，会用 MoviePilot 已有用户数据快照即时计算。
- **`/site/signin/*`**：无需另装 PT插件；AgentTrust 会本地构造 PTSiteSignIn 实例执行签到（站点凭据、浏览器引擎配置沿用 MoviePilot 站点管理与 PTSiteSignIn 配置）。
- **订阅消息下发 43101**：用户没有额度，让用户在小程序里点任意处 / 点 🔔 补充授权并确认勾选「总是保持以上选择」。
- **重装提示「插件变更正忙」**：等待几秒重试 `install?force=true`。

## 二次开发与升级

修改 `plugins.v3/agenttrust/__init__.py` 后请同步更新：

1. 类属性 `plugin_version`；
2. `package.v3.json` 的 `AgentTrust.version`；
3. `package.v3.json` 的 `history` 追加版本说明；
4. `CHANGELOG.md` 记录变更。

然后同步到 MoviePilot 的 `config/local-plugins/` 并执行 `install?force=true` 热重载（配置与数据保留）。更多约定见 [docs/development.md](docs/development.md)。

## 配套小程序

- 小程序仓库：[chendouzi111/moviepilot-agent-miniapp](https://github.com/chendouzi111/moviepilot-agent-miniapp)
- 实际部署拓扑：NAS 与一台有公网 IP 的服务器都装 Tailscale，服务器 Nginx 反向代理到 NAS 的 Tailscale IP + MoviePilot 端口；域名已 ICP 备案并配置免费 SSL 证书（公网只暴露服务器 443）。没有公网 IP 时可用内网穿透替代，但安全性和响应速度取决于中转服务。
- 个人认证小程序未做备案时只能发布体验版，且需在后台添加体验成员才能使用；详见小程序仓库 README。
- 小程序方负责：登录、SSE 智能体对话、卡片搜索订阅、通知展示、功能卡片、微信订阅消息授权与自动补满 10 次额度。

## 安全说明

- 本仓库不含任何凭据；`API_TOKEN`、微信 AppSecret 均在部署时配置并保存在 MoviePilot。
- 所有 `/site/*`、`/admin/*`、`/net/check` 接口在插件内再次校验 `super_user`；普通 Bearer 用户无法越权。
- 微信推送使用 `urllib` 直接请求微信 API，不依赖第三方服务。

## 许可证

[MIT](LICENSE) © chendouzi
