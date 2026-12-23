# 更新日志

## 2026-12-23 已停更

- 本项目（直连版插件 AgentTrust）已停止更新，请使用共享版：[moviepilot-agenttrust-relay](https://github.com/chendouzi111/moviepilot-agenttrust-relay)。
- 共享版小程序：[moviepilot-relay-miniapp](https://github.com/chendouzi111/moviepilot-relay-miniapp)。
- 新方案：普通用户无需公网 IP / 域名，NAS 插件出站 WSS 连接中转服务器，端到端加密访问家里的 MoviePilot。

## v1.4.1 — 2026-12-21

- 系统状态接口并发拉取 MP 仪表盘与插件运行时摘要；整体自查调优。

## v1.4.0 — 2026-12-21

- 新增插件管理接口（仅管理员）：`GET /admin/plugins`、`POST /admin/plugin/toggle`、`POST /admin/plugin/reload`。
- 新增 `GET /admin/system`：聚合系统版本、运行时长、CPU、内存、存储、本月入库、插件运行时。
- 启停插件改为修改配置 `enabled` 位并回读校验（修复误用 `instance/{id}/enabled` 卸载插件导致 MP 面板配置页 404 的问题）；禁止停用 AgentTrust 自身。

## v1.3.1 — 2026-12-21

- 保号查询改为复用 `PTDepilerMp` 的规则与字段定义，现场刷新站点用户数据并计算等级 / 分享率 / 做种 / 上传量缺口；`_fmt_bytes` 改为 1000 进制。

## v1.3.0 — 2026-12-21

- 新增站点管理接口（仅管理员）：站点状态与用户数据、站点签到（复用 PTSiteSignIn）、站点刷新（连接测试 + 用户数据）、GitHub 网络检测。

## v1.2.0 — 2026-12-21

- 新增微信订阅消息推送：绑定 openid、上报授权额度、后台扫描 outbox 推送（订阅成功 / 开始下载 / 入库完成）。

## v1.1.0 — 2026-12-21

- 新增按登录用户查询通知（订阅、下载开始、入库完成）接口，带海报字段，供小程序展示进度消息。

## v1.0.0 — 2026-12-21

- 初始版本：授信用户名单配置、详情页与查询接口。

## v1.5.0 (2026-12-23)

- 自给自足：内置 PT 站点保号状态（PTDepilerMp）的规则模块与 258 个站点规则副本（`plugins.v3/agenttrust/deps/ptdepiler_rules/`），保号查询不再依赖该插件是否安装。
- 站点签到改为自给执行：优先复用已加载的 PTSiteSignIn 实例；未加载时本地构造 PTSiteSignIn 实例（并读取其已保存的签到配置）直接执行 `run_sign_in`。
- 保号查询首次无缓存时（`/site/keep/result`）自动用 MoviePilot 已有站点快照即时计算，无需先点「开始查询」。
- 站点列表读取改为走 MoviePilot API，避免依赖宿主同步事务上下文。

## AgentTrustRelay v1.0.0 (2026-12-23)

- 共享版（方案 C）的「微信互联中转」插件升级为 1.0.0：集成 AgentTrust 全部能力（授信名单/校验、通知聚合、微信订阅消息推送、站点状态/签到/刷新/保号查询、插件管理、系统状态、GitHub 网络检测），共享版小程序只需安装本插件。
- 保号查询内置 PT 站点保号状态规则（deps/ptdepiler_rules/），签到自给执行（优先复用已加载 PTSiteSignIn，否则本地自建实例）。
- 工作站插件配置新增 trusted_users / wechat_appid / wechat_appsecret / wechat_template_id / wechat_state 字段。
- 绑定二维码每次随机生成 confirm_code（本次安全码），120 秒有效。
- 共享版小程序 2.4.0 请求路径统一切换到 `/api/v1/plugin/AgentTrustRelay/*`。
