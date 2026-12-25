# 安装教程（微信直连标准版 / AgentTrust）

## 1. 前置条件

- MoviePilot v3（`>=3.0.0`）。
- 小程序需能通过 HTTPS 访问 MoviePilot 的公开地址（域名已完成备案；可使用自己的反向代理/服务器，或使用「微信直连网关版」通过阿里云 ESA 暴露）。
- 微信小程序 AppID/AppSecret 与订阅消息模板 ID（在微信公众平台申请/获取）。

## 2. 安装插件

1. 插件市场索引：`https://github.com/chendouzi111/MoviePilot-Plugins` → 搜索「微信直连标准版」→ 安装 `AgentTrust` 2.3.0。
2. 或把本仓库 `https://github.com/chendouzi111/moviepilot-agenttrust` 加为市场源安装。
3. 或本地安装：把 `plugins.v3/agenttrust/` 复制到 `/config/local-plugins/plugins.v3/`，合并 `package.v3.json` 后重载。

## 3. 配置

在 MoviePilot 插件页「微信直连标准版」填写：

| 字段 | 说明 |
| --- | --- |
| 启用插件 | 开 |
| 授信用户 | 可使用智能体的普通用户（管理员始终可用） |
| 微信小程序 AppID | 用于 `wx.login` code 换取 openid 与订阅消息 |
| 微信小程序 AppSecret | 仅保存在插件配置；不要提交到公开仓库 |
| 订阅消息模板 ID | 新电视剧订阅通知模板 |
| 跳转版本 | 体验版选 `trial`，正式版选 `formal` |
| 定时自动站点签到 | 按需开启；选择日期/时间后自动转为 cron 表达式 |
| 自动签到日期 / 时间 | 日期留空=每天；时间格式 `HH:MM`，例如 `08:00` |

## 4. 小程序端配置

1. 使用仓库 `moviepilot-agent-miniapp`（MP小程序直连版）。
2. 修改 `utils/config.js`：`baseUrl` 填 MoviePilot 公开地址（HTTPS），`subscribeTemplateId` 填订阅消息模板 ID；`pluginId` 默认 `AgentTrust`。
3. 在微信公众平台将 `baseUrl` 的域名加入 request 合法域名；上传/设为体验版/正式版。
4. 打开小程序直接进入登录页，使用 MoviePilot 账号登录。

## 5. 验证

- `GET /api/v1/plugin/AgentTrust/trusted`（X-API-KEY）返回授信名单。
- 登录小程序后 `/api/v1/plugin/AgentTrust/check` 返回 `allowed=true`（管理员或授信用户）。
- 管理页/功能卡片可访问站点/插件/系统接口。

## 6. 卸载

MoviePilot 卸载普通插件可能保留配置/数据；签到结果保存在 `/config/agenttrust-signin-result.json`（可手动删除）。如需重新干净安装，请同时删除插件配置与 `plugindata` 中该插件行。
