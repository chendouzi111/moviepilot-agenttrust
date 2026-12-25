# 项目架构与连接架构（微信直连标准版）

## 连接架构

```text
┌────────────────────┐   HTTPS（JSON + 用户 JWT）   ┌──────────────────────────────┐
│ MP小程序直连版      │ ───────────────────────────▶ │ MoviePilot v3 :3000          │
│ （用户手机）         │ ◀─────────────────────────── │ ├─ 原生 API/智能体/SSE/订阅   │
└────────────────────┘                              │ └─ AgentTrust 插件 API       │
                                                     └──────────────┬───────────────┘
                                                                    │
                                                                    ▼
                                                      PT 站点 / 下载器 / 通知 outbox / 微信 API
```

- 小程序不需要绑定 NAS，不需要中转 Gateway；打开即登录 MoviePilot。
- 小程序通过 `utils/api.js` 将内部插件路径统一重写到直连插件（默认 `AgentTrust`，可回退 `AgentTrustGateway`）。
- 插件 API 全部由 MoviePilot 进程提供，数据落本机数据库；微信 AppSecret 仅存插件配置。

## 项目架构

```text
plugins.v3/agenttrust/
├─ __init__.py        插件生命周期 + 配置/表单/页面 + 全部 API + 微信推送后台任务
├─ selfservice.py     站点签到/保号查询自给执行（内置签到引擎，调用本机 MP API）
└─ deps/
   ├─ ptsignin_core/ 内置 PT 签到核心（HTTP/Playwright）
   └─ ptdepiler_rules/ 内置 PT 站点保号规则
```

## 关键流程

1. 登录：小程序 `POST /api/v1/login/access-token` → 获取 JWT 存本地；后续请求带 `Authorization: Bearer`。
2. 权限：`GET /api/v1/plugin/AgentTrust/check` → 决定普通/授信/管理员身份与菜单。
3. 智能体：`POST /api/v1/message/agent/stream` SSE；`choice` 回调 `POST /api/v1/message/agent/callback`。
4. 微信推送：`wx.login` → `/wx/bind` 绑定；订阅授权 → `/wx/quota` +1；后台 `WxSubscribePush` 每 15 秒扫描 `outboxmessage` 并发送订阅消息。
5. 管理卡片：站点/保号/签到/插件/系统/设置通过插件 API 或 MoviePilot 原生 API 完成。
6. 站点签到：内置 `deps/ptsignin_core` 直接读取所有启用站点并签到（HTTP 优先，必要时本机 Playwright）；结果写入 `/config/agenttrust-signin-result.json`，不依赖任何第三方签到插件。

## 安全与隐私

- 用户密码只用于登录 MoviePilot，不保存明文；JWT 存小程序本地。
- AppSecret 存 MoviePilot 插件配置，不上传第三方；公开仓库不含真实密钥。
- 无中转网关/公网中继，数据仅在小程序与 MoviePilot 之间传输。
