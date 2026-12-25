# 微信直连标准版（AgentTrust）

MoviePilot v3 插件：为「MP小程序直连版」提供授信鉴权、通知聚合、微信订阅消息推送，以及站点状态/签到/保号、插件管理、系统状态等接口服务。

- 配置：`enabled`、`trusted_users`、`wechat_appid`、`wechat_appsecret`、`wechat_template_id`、`wechat_state`。
- 站点签到：内置独立签到核心（`deps/ptsignin_core`），不依赖 PTSiteSignIn 等第三方插件；手动接口 `/site/signin/start` + 定时自动签到（`auto_signin_enabled`、`auto_signin_date`、`auto_signin_time`，保存自动转 cron，后台按时触发），自动签到所有启用站点。
- 不包含 Relay Gateway/ESA；需要 ESA 自动配置请使用「微信直连网关版 AgentTrustGateway」。
- 详细文档见仓库根目录 `README.md` 与 `docs/`。
