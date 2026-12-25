# 微信直连标准版（AgentTrust）

<p align="center">MoviePilot v3 插件（ID：<code>AgentTrust</code>）：为「MP小程序直连版」提供授信鉴权、通知聚合、微信订阅消息推送、站点/插件/系统管理接口服务；内置独立站点签到核心，不依赖第三方插件。小程序直接连接 MoviePilot，不使用 NAS 绑定与中转网关。</p>

## 定位

- **微信直连标准版** = 直连小程序的最小完整后端插件：没有 Relay Gateway、没有 ESA 自动配置。
- 打开 MP小程序直连版直接进入 MoviePilot 登录页；登录后所有功能（智能体、订阅/下载/入库、站点、插件、系统设置等）与 MP小程序公共版一致（只去掉了绑定 NAS/网关相关页面）。
- 需要阿里云 ESA 自动配置/证书时，使用同系列「微信直连网关版」（`AgentTrustGateway`）或「微信互联网关版」（`AgentTrustRelay`）。

当前版本：**2.3.0**。

## 功能特性

- **智能助手权限**：统一由 MoviePilot 用户管理 → 用户权限 → 智能助手（`permissions.agent`）控制；超级管理员始终可用。
- **智能体鉴权**：`/check` 返回用户名、是否管理员、是否授信、`allowed`。
- **通知聚合**：按登录用户聚合订阅成功、下载开始、入库完成通知（带海报/评分/主演等）。
- **微信订阅消息推送**：绑定 openid、记录授权额度（上限 200）、后台扫描 MoviePilot outbox 并发送模板消息；失败自动刷新 access_token 重试。
- **站点管理（仅管理员）**：站点状态与用户数据、站点签到（手动接口 + 定时自动签到：插件页选择执行日期/时间，自动转换为 cron 表达式，后台 30 秒检查并触发内置签到引擎）、站点刷新、保号现场查询（内置 PT 站点保号规则；若已加载 `PTDepilerMp` 实例则优先复用其规则/快照，否则使用内置规则自给计算）、GitHub 网络检测。
- **插件与系统管理（仅管理员）**：安装插件列表、启用/停用（配置 `enabled` 位，不卸载实例）、重载、系统状态摘要。
- **自给自足**：内置保号规则与完整站点签到核心（`deps/ptsignin_core`）；自动签到全部启用的 MoviePilot 站点，不需要安装或配置 `PTDepilerMp` / `PTSiteSignIn` 等任何第三方插件。
- **定时自动站点签到**：插件页开启开关后选择日期/时间；留空日期=每天执行；保存后转换为 cron 表达式，插件页显示当前计划与最近触发结果。
- 已移除旧 Relay 连接器/中转能力与旧 openid 迁移。

## 安装教程

### 通过索引仓库（推荐）

1. MoviePilot 插件市场源添加 `https://github.com/chendouzi111/MoviePilot-Plugins`。
2. 搜索「微信直连标准版」，安装 `AgentTrust` 2.3.0。

### 从本仓库安装

- 把 `https://github.com/chendouzi111/moviepilot-agenttrust` 加入插件市场源安装；或复制 `plugins.v3/agenttrust/` 到 `/config/local-plugins/plugins.v3/` 并合并 `package.v3.json`。

## 配置

| 配置项 | 说明 |
| --- | --- |
| `enabled` | 启用插件 |
| 智能助手权限 | — | 统一由 MoviePilot 用户管理 → 用户权限 → 智能助手控制 |
| `wechat_appid` | 微信小程序 AppID（用于订阅消息与 `wx.login` 换 openid） |
| `wechat_appsecret` | 微信小程序 AppSecret（只保存在插件配置中） |
| `wechat_template_id` | 订阅消息模板 ID |
| `wechat_state` | 推送跳转版本：`developer` / `trial` / `formal` |
| `auto_signin_enabled` | 定时自动站点签到开关（默认关闭） |
| `auto_signin_date` | 自动签到日期 `YYYY-MM-DD`，留空=每天 |
| `auto_signin_time` | 自动签到时间 `HH:MM`（默认 `08:00`），保存后转换为 cron |

## 使用教程

1. 安装启用插件，填写授信用户与微信小程序配置。
2. 配置并上传「MP小程序直连版」（仓库 `moviepilot-agent-miniapp`），`utils/config.js` 的 `baseUrl` 指向 MoviePilot 直连地址（如 `https://mp.example.com`）。
3. 打开小程序直接进入 MoviePilot 登录页 → 使用 MoviePilot 账号登录。
4. 管理员/授信用户可使用智能体；所有用户可使用搜索/订阅/下载/入库/通知；管理员可使用站点/插件/系统管理卡片。
5. 微信订阅消息：在小程序内授权后，插件定时扫描 outbox 推送通知。
6. 定时自动签到：在插件页打开「定时自动站点签到」，选择日期（留空=每天）和时间（如 08:00），保存后自动转换为 cron 表达式并由后台服务执行；插件详情页显示当前计划与最近触发结果。

## 接口文档

插件路由前缀：`/api/v1/plugin/AgentTrust`。完整列表与示例：[docs/api.md](docs/api.md)。

## 项目架构

```text
MP小程序直连版 ──HTTPS(JSON + 用户 JWT)──▶ MoviePilot v3 :3000
                                             ├─ 原生 API（登录/媒体/订阅/下载/智能体/设置）
                                             └─ 本插件 /api/v1/plugin/AgentTrust/*（授信/通知/微信/站点/插件/系统）
```

```text
plugins.v3/agenttrust/
├─ __init__.py       插件生命周期、配置/表单/页面、全部 API 与后台推送
├─ selfservice.py    站点签到/保号现场查询自给执行（内置签到引擎）
└─ deps/
   ├─ ptsignin_core/ 内置 PT 签到核心（HTTP/Playwright，不依赖第三方签到插件）
   └─ ptdepiler_rules/ 内置 PT 站点保号规则
```

详细架构：[docs/architecture.md](docs/architecture.md)。

## 版本历史

- **v2.3.0（当前）**：智能助手权限统一读取 MoviePilot 用户管理 permissions.agent；移除插件内授信用户名单的权限判断，/check 返回官方权限状态。
- v2.2.0：站点签到改为内置独立签到核心，无需安装/配置第三方签到插件，自动签到所有启用站点；结果持久化到本地 JSON。
- v2.1.0：新增定时自动站点签到：插件页选择日期/时间自动转 cron，后台服务按时执行并展示最近结果。
- v2.0.0：改名「微信直连标准版」；明确为 MP小程序直连版提供授信/通知/微信推送/站点/插件/系统接口服务。
- v1.5.0：内置 PT 站点保号规则；保号首次无缓存即时计算（v2.2.0 起签到改为内置独立签到核心）。
- v1.4.1：系统状态接口并发拉取。
- v1.4.0：新增插件管理（列表/启用停用/重载）与系统状态摘要。
- v1.3.1：保号查询复用规则与快照。
- v1.3.0：新增站点管理接口。
- v1.2.0：微信订阅消息推送。
- v1.1.0：通知聚合。
- v1.0.0：初始授信名单与详情页。

## 版本区别

| 插件 | 适用小程序 | 连接方式 | ESA | 内嵌 Relay Gateway |
| --- | --- | --- | --- | --- |
| **微信直连标准版（本仓库）** | MP小程序直连版 | 直连 MoviePilot | ❌ | ❌ |
| 微信直连网关版 | MP小程序直连版 | 直连 MoviePilot（可经 ESA 边缘） | 可开关（默认关） | ❌ |
| 微信互联标准版 | MP小程序公共版 | 外部 Relay Gateway | ❌ | ❌ |
| 微信互联网关版 | MP小程序公共版 | 内嵌/外部 Relay Gateway | 可开关（默认关） | ✅（默认开） |

## 安全与隐私

- 微信 AppSecret 只保存在 MoviePilot 插件配置中，仓库已脱敏，不含真实密钥/域名。
- 数据来自 MoviePilot 本机 API 与数据库，不向第三方上传。
- 卸载普通插件时 MoviePilot 保留配置/数据；需要彻底清理请同时删除插件配置与 data。