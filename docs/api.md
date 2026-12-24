# 接口文档（AgentTrust / 微信直连标准版）

插件路由前缀：`/api/v1/plugin/AgentTrust`。认证：`bear` 接受用户 JWT 与 `X-API-KEY`；`apikey` 只接受 API Key。

| 方法 | 路径 | 权限 | 说明 |
| --- | --- | --- | --- |
| GET | `/trusted` | API Key | 查询授信名单与启用状态 |
| GET | `/check` | 登录 | `{username, super_user, trusted, allowed, enabled}` |
| GET | `/notifications?limit=30` | 登录 | 当前用户的通知聚合 |
| POST | `/wx/bind` | 登录 | `{code}`：`wx.login` code 换 openid 并绑定当前用户 |
| POST | `/wx/quota` | 登录 | `{count?, event_id?}`：上报订阅授权次数 |
| GET | `/wx/status` | 登录 | `{bound, quota, push_ready}` |
| GET | `/site/status` | 管理员 | 站点状态与用户数据 |
| POST | `/site/signin/start` | 管理员 | 启动签到任务 |
| GET | `/site/signin/result` | 管理员 | 签到结果 |
| POST | `/site/refresh/start` | 管理员 | 启动站点刷新（连接测试 + 用户数据） |
| GET | `/site/refresh/result` | 管理员 | 刷新结果 |
| POST | `/site/keep/start` | 管理员 | 启动保号现场查询 |
| GET | `/site/keep/result` | 管理员 | 保号查询结果（保号等级/要求/当前/缺口） |
| GET | `/admin/plugins?page=&count=` | 管理员 | 已安装插件列表 |
| POST | `/admin/plugin/toggle?id=&enabled=0|1` | 管理员 | 启用/停用插件（配置 `enabled` 位；不卸载实例；本插件自身不可停用） |
| POST | `/admin/plugin/reload?id=` | 管理员 | 重载插件 |
| GET | `/admin/system` | 管理员 | 系统状态摘要 |
| POST | `/net/check` | 管理员 | GitHub 等网络检测 |

## 小程序使用的 MoviePilot 原生接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/v1/login/access-token` | 账号密码登录（form-urlencoded），返回 `access_token` |
| GET | `/api/v1/user/current` | 当前用户信息；`PUT` 修改密码 |
| GET | `/api/v1/media/search?title=` | 媒体搜索 |
| POST/GET/DELETE | `/api/v1/subscribe/` | 订阅创建/查询/删除 |
| GET | `/api/v1/download/`、`/api/v1/download/start|stop/{hash}` | 下载列表/暂停继续 |
| GET | `/api/v1/history/transfer` | 入库记录 |
| GET/POST/DELETE | `/api/v1/message/agent/sessions...`、`/api/v1/message/agent/stream`、`/api/v1/message/agent/callback` | 智能体会话/流式/回调 |
| GET | `/api/v1/plugin/?state=installed`、`/api/v1/plugin/form/{id}`、`/api/v1/plugin/{id}` | 插件管理与配置 |
| GET/POST | `/api/v1/system/settings/catalog`、`/api/v1/system/setting/{key}` | 系统设置 |

## 错误格式

- HTTP 401：`{success:false,message:"Not authenticated"}` 或登录失效；小程序清 token 回登录页。
- 业务失败：`{success:false,message:"..."}`；HTTP 4xx 的 `detail` 也会被小程序解析显示。

## 示例

```bash
curl -H "X-API-KEY: $MP_API_TOKEN" http://127.0.0.1:3000/api/v1/plugin/AgentTrust/trusted
curl -H "Authorization: Bearer $USER_JWT" http://127.0.0.1:3000/api/v1/plugin/AgentTrust/check
```
