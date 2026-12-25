# YouTube MCP

托管型远程 MCP 服务器（Streamable HTTP），为 AI Agent 提供 43 个工具，上传与管理 YouTube 视频、字幕、评论、播放列表及频道 Analytics。

[官网](https://honetrue.top/youtube-mcp?utm_source=github&utm_medium=readme_zh&utm_campaign=platform_youtube) · [控制台](https://honetrue.top/register?utm_source=github&utm_medium=readme_zh&utm_campaign=platform_cta_zh) · [工具参考](docs/tools.md)

## 概述

YouTube MCP 属于 Google MCP 系列：托管型远程 MCP 服务器，通过 Streamable HTTP 把 Google API 提供给 AI Agent。本套餐只暴露 **YouTube MCP** 的工具，客户端只加载所需工具，保持 Agent 上下文精简。

服务端代为完成 Google OAuth 2.0 授权流程，客户端无需自行申请 Google Cloud 项目、OAuth 客户端或 API 凭据。

## 端点

| 项目 | 值 |
|---|---|
| URL | `https://honetrue.top/mcp/youtube` |
| 传输方式 | Streamable HTTP |
| 鉴权 | `Authorization: Bearer gmp_...`（平台授权码） |
| 工具数 | 43 |

平台授权码只绑定本套餐，无法访问其他平台端点；明文只显示一次。

## 能力

| 模块 | 说明 |
|---|---|
| 视频管理 | 上传视频、修改标题/描述/标签、设置缩略图、删除视频、评分与分类查询。 |
| 字幕与评论 | 字幕上传/修改/删除，评论列表、回复、审核与标记垃圾评论。 |
| 播放列表与频道 | 创建和管理播放列表、播放列表条目、订阅、频道资料与搜索。 |
| YouTube Analytics | 频道分析报表与分组管理。 |
| Google 账号 | 返回当前连接的 Google 账号身份。 |

完整工具清单见 [docs/tools.md](docs/tools.md)。

## 接入步骤

1. 在控制台注册账号，进入会员中心的本平台页面。
2. 订阅 **YouTube MCP** 套餐。
3. 为本平台授权 Google 账号（只请求本平台所需 Google 权限）。
4. 生成平台授权码（`gmp_...`）。
5. 把 MCP 服务器添加到你的客户端：

### OpenClaw

```bash
openclaw mcp add youtube-mcp \
  --url https://honetrue.top/mcp/youtube \
  --transport streamable-http \
  --header "Authorization=Bearer gmp_your_code"
```

### 通用 MCP 客户端

```json
{
  "mcpServers": {
    "youtube-mcp": {
      "type": "http",
      "url": "https://honetrue.top/mcp/youtube",
      "headers": {
        "Authorization": "Bearer gmp_your_code"
      }
    }
  }
}
```

如果客户端不接受未知字段，请去掉 `"type"`。`"transport": "streamable-http"` 不是客户端标准配置字段，因此示例中不再使用。独立配置文件见 [examples/mcp-config.json](examples/mcp-config.json)。

## 示例提问

- 「上传 product-demo.mp4 到我的 YouTube 频道并设置标题、描述和标签。」
- 「回复最近 7 天未回复的评论。」
- 「查看频道最近 28 天的观看时长和前 10 个视频。」
- 「把新品视频加入「产品演示」播放列表并设置缩略图。」

## 安全说明

- 不收集、不存储 Google 密码。
- OAuth token 使用 AES-256-GCM 加密存储；每个平台独立保存自己的授权记录。
- 授权码只存 SHA-256 哈希，明文仅显示一次。
- 所有写/删除工具都需要预览 + 一次性 `confirm_token` 二次确认（`dry_run: true` 只预览不执行）。
- 授权码和平台授权可随时在会员中心撤销。
- HTTP 安全响应头包含 CSP、HSTS、X-Frame-Options、X-Content-Type-Options、Referrer-Policy。

安全问题请按 [SECURITY.md](SECURITY.md) 反馈。

## 其他 Google MCP 套餐

- [GA4 + Search Console MCP](https://github.com/HoneTrue666/google-analytics-mcp)
- [YouTube MCP](https://github.com/HoneTrue666/youtube-mcp)
- [Google Ads MCP](https://github.com/HoneTrue666/google-ads-mcp)
- [Google Drive + Calendar + Sheets MCP](https://github.com/HoneTrue666/google-drive-mcp)
- [Google Tag Manager MCP](https://github.com/HoneTrue666/google-tag-manager-mcp)
- [PageSpeed Insights MCP](https://github.com/HoneTrue666/pagespeed-insights-mcp)
- [Google MCP 总文档（全量端点）](https://github.com/HoneTrue666/google-mcp)

## 许可与商标

本仓库文档按 [LICENSE](LICENSE) 条款提供，不包含托管服务源码。

Google、Google Ads、Google Analytics、Search Console、YouTube、Google Tag Manager、Google Drive、Google Calendar、Google Sheets 是 Google LLC 的商标。本项目与 Google LLC 无关联，也未获其认可。Google API 的使用遵循 [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)（含 Limited Use 要求）。
