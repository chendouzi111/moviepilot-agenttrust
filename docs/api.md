# 接口文档（AgentTrust 插件）

所有路由前缀：`/api/v1/plugin/AgentTrust`。返回信封与 MoviePilot 插件规范一致：

```json
{"success": true, "message": "ok", "data": {}}
```

鉴权：

- `apikey`：`X-API-KEY: <MoviePilot API_TOKEN>`（`API_TOKEN` 在 `config/app.env`）
- `bear`：`Authorization: Bearer <MoviePilot 登录 JWT>`（用户登录后获得；管理员 `super_user` 自动拥有管理接口权限）

错误时通常返回 `{"success": false, "message": "..."}`；非法的 JWT 由 MoviePilot 鉴权层返回 401。

## 1. 用户与授信

### GET `/trusted`（apikey）

查询授信用户名单。

```json
{"success": true, "data": {"trusted": ["family_user"]}}
```

### GET `/check`（bear）

校验当前登录用户能否使用智能体。

```json
{
  "success": true,
  "data": {
    "username": "family_user",
    "super_user": false,
    "trusted": true,
    "allowed": true,
    "enabled": true
  }
}
```

规则：`allowed = super_user or (enabled and username in trusted_users)`；`super_user` 来自 MoviePilot 令牌载荷。管理员始终 `allowed: true`，即使插件停用（但 `enabled` 会是 `false`）。

### GET `/notifications?limit=30`（bear）

返回当前用户可见的最近通知（`limit` 1–60）。包含所有入库完成通知，以及本人的订阅成功 / 下载开始通知，按时间倒序。

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "key": "m1234",
        "mtype": "整理入库",
        "title": "庆余年 第三季",
        "text": "已入库 1 集 ...",
        "poster": "https://.../poster.jpg",
        "time": "2026-12-21 20:30:00"
      }
    ]
  }
}
```

`key` 以 `m` 开头来自 MP 的 Message 表，以 `o` 开头来自 outbox 事件；`poster` 可能为空字符串。

## 2. 微信订阅消息

### POST `/wx/bind`（bear）

body：`{"code": "wx.login() 返回的 code"}`

插件使用配置的 AppID/AppSecret 调微信 `sns/jscode2session`，保存 `username → openid`。

```json
{"success": true, "data": {"bound": true, "quota": 3, "openid_tail": "9f3a"}}
```

失败信息：`缺少 code` / `未配置小程序 AppID / AppSecret` / `微信接口请求失败` / `微信校验失败（errcode）`。

### POST `/wx/quota`（bear）

body：`{"count": 1}`（可传正整数；服务端限制单人累计上限 50）

```json
{"success": true, "data": {"quota": 11}}
```

### GET `/wx/status`（bear）

```json
{
  "success": true,
  "data": {
    "bound": true,
    "quota": 11,
    "openid_tail": "9f3a",
    "push_ready": true
  }
}
```

`push_ready` 表示插件里 AppID、AppSecret、模板 ID 三项是否都配置齐全。

## 3. 站点管理（仅管理员）

所有接口在插件内校验 `super_user`，否则返回 `{"success": false, "message": "暂不可用"}`。

### GET `/site/status`

读取 MP 站点列表及各站点账号数据（等级、分享率、做种、上传/下载、魔力、更新时间等）。

```json
{
  "success": true,
  "data": {
    "sites": [
      {
        "site": "织梦",
        "level": "Veteran User",
        "ratio": 4.02,
        "seeding": 128,
        "uploaded": 1234567890,
        "downloaded": 307000000,
        "bonus": 12345,
        "updated_time": "2026-12-21 15:50:00",
        "err_msg": ""
      }
    ]
  }
}
```

### POST `/site/signin/start` + GET `/site/signin/result`

后台线程调用 `PTSiteSignIn.run_sign_in(False)`；`result` 返回：

```json
{"success": true, "data": {"running": false, "items": [{"site": "织梦", "status": "success", "message": "签到成功（300）", "ran_at": "2026-12-21 15:50:00"}]}}
```

未安装 PTSiteSignIn 时返回 `{"success": false, "message": "未找到已安装的站点签到插件"}`。

### POST `/site/refresh/start` + GET `/site/refresh/result`

逐个站点做连接测试并刷新站点用户数据；start 立即返回 `{"running": true, "started": true}`，result 返回 `{running, done, items}`。

### POST `/site/keep/start` + GET `/site/keep/result`

保号现场查询：先刷新站点账号数据，再复用 `PTDepilerMp` 的规则和字段计算保号缺口（不是读历史缓存）。

`result` 示例（`items[]`）：

```json
{
  "site": "织梦",
  "current_level": "Veteran User",
  "retained": false,
  "current": {"ratio": 4.02, "seeding": 128, "upload": 3460000000000, "download": 861000000000, "bonus": 12345},
  "details": [
    {"key": "days", "label": "注册时长", "need": "满 700 天", "have": "888 天", "status": "ok", "gap": ""},
    {"key": "ratio", "label": "分享率", "need": "≥ 4.55", "have": "4.02", "status": "gap", "gap": "还差 0.53"},
    {"key": "uploaded", "label": "上传量（按分享率折算）", "need": "≥ ...", "have": "...", "status": "gap", "gap": "还差 1.83TB"}
  ]
}
```

- `retained`: 是否已满足当前等级保号要求。
- `details[].status`: `ok` / `gap` / `unknown`。
- 依赖 `app.plugins.ptdepilermp.rules`：未安装 PTDepilerMp 时返回提示（需要该插件）。

### POST `/net/check`

检测 NAS 本机访问 GitHub 主站 / API / Raw / Codeload 的连通性（直连失败会尝试本机代理 `172.17.0.1:7890` 并标注 `via: "代理"`）。

```json
{"success": true, "data": {"items": [{"name": "GitHub 主站", "url": "https://github.com/", "ok": true, "code": 200, "ms": 320, "via": "直连", "note": "", "error": ""}]}}
```

## 4. 插件与系统管理（仅管理员）

### GET `/admin/plugins?page=1&count=10`

分页参数 `count` 上限 20。返回已安装插件列表：

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "NATdetect",
        "name": "NAT 检测",
        "version": "1.0.0",
        "author": "...",
        "desc": "...",
        "enabled": true,
        "instance_loaded": true,
        "is_local": false,
        "has_update": false,
        "auth_level": 1
      }
    ],
    "total": 54,
    "page": 1,
    "count": 10,
    "enabled_count": 31
  }
}
```

字段含义：

- `enabled`：插件配置的启用位（来自 MP 插件对象的 `state`），也是 MP 面板「启用」开关的语义。
- `instance_loaded`：插件实例当前是否已加载（MP 的 `is_enabled`），不等同于启用；有些插件停用后实例仍加载。
- `is_local`：是否本地插件；`has_update`：插件市场是否有更新。

### POST `/admin/plugin/toggle?id=<plugin_id>&enabled=0|1`

启用 / 停用插件：

1. `GET /api/v1/plugin/{id}` 取**完整**配置；
2. 只修改 `enabled` 字段后 `PUT /api/v1/plugin/{id}`；
3. 回读 `GET /api/v1/plugin/{id}` 校验 `enabled` 是否生效；若实例未加载则先启用实例。

**不要**调用 `POST /api/v1/plugin/instance/{id}/enabled`：它会卸载插件实例，导致 MP 面板打开配置报「插件配置加载失败，请稍后重试」。禁止停用 AgentTrust 自身（`{"success": false, "message": "不能停用智能体授信插件自身"}`）。

返回：`{"success": true, "message": "已启用：NATdetect"}` 或 `已停用：...`。

### POST `/admin/plugin/reload?id=<plugin_id>`

调用 MP `POST /api/v1/plugin/reload/{id}` 重载插件，返回 `{"success": true, "message": "已重载"}`。

### GET `/admin/system`

并发拉取 MoviePilot 的 `dashboard/system`、`dashboard/cpu`、`dashboard/memory`、`dashboard/storage`、`dashboard/statistic`、`plugin/runtime`，汇总为：

```json
{
  "success": true,
  "data": {
    "system": {"version": "v3.3.7", ...},
    "cpu": {"percent": 20.6, ...},
    "memory": {...},
    "storage": {...},
    "statistic": {...},
    "plugins": {...}
  }
}
```

任一子接口失败时该字段返回空对象（`cpu` 为 `null`），不影响其他字段。

## 5. 后台任务约定

站点签到 / 站点刷新 / 保号现场查询均为「start + result」：

1. 客户端 `POST .../start`，立即返回 `{"data": {"started": true, "running": true}}`（已有任务在跑时返回 `started: false, running: true`）。
2. 客户端每 1.5 秒轮询 `GET .../result`（建议最多 40 次）；`running: false` 时读取 `items`。
3. 结果保存在插件进程内存中，重启 MoviePilot 后清空，需要重新查询。

## 6. 调用示例

```bash
BASE=http://127.0.0.1:3000/api/v1/plugin/AgentTrust
TOKEN=<API_TOKEN>

# 授信名单（apikey）
curl -s "$BASE/trusted" -H "X-API-KEY: $TOKEN"

# 站点状态（管理员 Bearer）
curl -s "$BASE/site/status" -H "Authorization: Bearer $JWT"

# 系统状态（管理员 Bearer）
curl -s "$BASE/admin/system" -H "Authorization: Bearer $JWT"

# 停用 / 启用插件
curl -s -X POST "$BASE/admin/plugin/toggle?id=NATdetect&enabled=0" -H "Authorization: Bearer $JWT"
curl -s -X POST "$BASE/admin/plugin/toggle?id=NATdetect&enabled=1" -H "Authorization: Bearer $JWT"
```
