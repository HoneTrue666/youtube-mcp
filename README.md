# YouTube MCP Server

Hosted remote MCP server (Streamable HTTP) that gives AI agents 43 tools to upload and manage YouTube videos, captions, comments, playlists and channel Analytics.

[Website](https://honetrue.top/youtube-mcp?utm_source=github&utm_medium=readme&utm_campaign=platform_youtube) · [Console](https://honetrue.top/register?utm_source=github&utm_medium=readme&utm_campaign=platform_cta) · [Tool reference](docs/tools.md)

## Overview

YouTube MCP is part of the Google MCP family: hosted remote MCP servers that expose Google APIs to AI agents over Streamable HTTP. This package is scoped to **YouTube MCP** so the client only loads the tools it needs, keeping the agent context small.

The server handles the Google OAuth 2.0 flow on behalf of the user, so clients do not need a Google Cloud project, OAuth client or API credentials.

## Endpoint

| Property | Value |
|---|---|
| URL | `https://honetrue.top/mcp/youtube` |
| Transport | Streamable HTTP |
| Authentication | `Authorization: Bearer gmp_...` (platform authorization code) |
| Tools | 43 |

A platform authorization code is bound to this package and cannot be used on other platform endpoints. The plaintext code is shown only once.

## Capabilities

| Area | What it does |
|---|---|
| Video management | Upload videos, update title/description/tags, set thumbnails, delete videos, rate and list categories. |
| Captions and comments | Upload, update and delete captions; list comments, reply, moderate and mark spam. |
| Playlists and channel | Create and manage playlists, playlist items, subscriptions, channel info and search. |
| YouTube Analytics | Channel analytics reports and group management. |
| Google Account | Connected Google account identity for context. |

The complete tool list is in [docs/tools.md](docs/tools.md).

## Setup

1. Create an account at the console and open this platform in the member center.
2. Subscribe to the **YouTube MCP** package.
3. Authorize a Google account for this platform (only this platform's Google scopes are requested).
4. Generate a platform authorization code (`gmp_...`).
5. Add the MCP server to your client:

### OpenClaw

```bash
openclaw mcp add youtube-mcp \
  --url https://honetrue.top/mcp/youtube \
  --transport streamable-http \
  --header "Authorization=Bearer gmp_your_code"
```

### Generic MCP client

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

Remove `"type"` if your client rejects unknown fields. The field `"transport": "streamable-http"` is not a standard client configuration field and is intentionally omitted. A standalone example is in [examples/mcp-config.json](examples/mcp-config.json).

## Example prompts

- "Upload product-demo.mp4 to my YouTube channel and set title, description and tags."
- "Reply to unanswered comments from the last 7 days."
- "Show watch time and the top 10 videos for the last 28 days."
- "Add the new product video to the "Product demos" playlist and set its thumbnail."

## Safety and security

- Google passwords are never collected or stored.
- OAuth tokens are encrypted at rest with AES-256-GCM; each platform keeps its own token record.
- Authorization codes are stored as SHA-256 hashes; plaintext is shown once.
- All write and delete tools require a preview plus a single-use `confirm_token` (pass `dry_run: true` for a preview without side effects).
- Codes and platform authorizations can be revoked at any time in the member center.
- HTTP security headers include CSP, HSTS, X-Frame-Options, X-Content-Type-Options and Referrer-Policy.

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## Other Google MCP packages

- [GA4 + Search Console MCP](https://github.com/HoneTrue666/google-analytics-mcp)
- [YouTube MCP](https://github.com/HoneTrue666/youtube-mcp)
- [Google Ads MCP](https://github.com/HoneTrue666/google-ads-mcp)
- [Google Drive + Calendar + Sheets MCP](https://github.com/HoneTrue666/google-drive-mcp)
- [Google Tag Manager MCP](https://github.com/HoneTrue666/google-tag-manager-mcp)
- [PageSpeed Insights MCP](https://github.com/HoneTrue666/pagespeed-insights-mcp)
- [All Google MCP docs (full-access endpoint)](https://github.com/HoneTrue666/google-mcp)

## License and trademarks

Documentation in this repository is provided under the terms in [LICENSE](LICENSE). The hosted service source code is not included.

Google, Google Ads, Google Analytics, Search Console, YouTube, Google Tag Manager, Google Drive, Google Calendar and Google Sheets are trademarks of Google LLC. This project is not affiliated with or endorsed by Google LLC. Use of Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.
