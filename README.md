## Tikin Remote MCP Server (`https://console.tikin.net/mcp`)

Connect **Claude Code**, **Cursor**, **OpenAI Codex CLI**, **Claude Desktop**, and **Cherry Studio** to **1,029 structured social media data endpoints** across **23 platforms** through Tikin's stateless **Streamable HTTP MCP** server.

No local server setup is required—this repository provides official client configuration templates, MCP Registry descriptors (`server.json` / `glama.json`), and a complete platform reference pointing to `https://console.tikin.net/mcp`.

- **MCP Endpoint**: `https://console.tikin.net/mcp` *(optional platform scope: `?platforms=tiktok,instagram,xiaohongshu`)*
- **Official MCP Registry ID**: `io.github.tikindata/tikin-mcp`
- **Authentication**: HTTP header `Authorization: Bearer <YOUR_TIKIN_API_KEY>` *(URL query keys are rejected with HTTP 400)*
- **Billing**: Pay-as-you-go from `$0.001`/call, no subscription, `$0` charge on HTTP 400 / 429 / 5xx errors
- **Get an API Key**: [Tikin Console API Keys](https://console.tikin.net/keys)
- **Interactive Config Generator**: [Guide (EN)](https://tikin.net/en/guide.html#mcp) · [中文指南](https://tikin.net/guide.html#mcp)

### Quick Setup

#### 1. Cursor / Cherry Studio / `.mcp.json` (Streamable HTTP)

See [`examples/mcp.json`](examples/mcp.json):

```json
{
  "mcpServers": {
    "tikin": {
      "type": "streamable-http",
      "url": "https://console.tikin.net/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_TIKIN_API_KEY>"
      }
    }
  }
}
```

To expose only selected platforms to your agent, append `?platforms=` to the URL—for example:
`https://console.tikin.net/mcp?platforms=tiktok,instagram,youtube`

#### 2. Claude Code CLI

```bash
claude mcp add --transport http --scope user tikin https://console.tikin.net/mcp \
  --header "Authorization: Bearer <YOUR_TIKIN_API_KEY>"
```

#### 3. OpenAI Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.tikin]
url = "https://console.tikin.net/mcp"
bearer_token_env_var = "TIKIN_API_KEY"
```

#### 4. Claude Desktop (Stdio Bridge via `mcp-remote`)

See [`examples/claude-desktop-stdio.json`](examples/claude-desktop-stdio.json) (requires Node.js 18+):

```json
{
  "mcpServers": {
    "tikin": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://console.tikin.net/mcp",
        "--header",
        "Authorization: Bearer <YOUR_TIKIN_API_KEY>"
      ]
    }
  }
}
```

### 4 Progressive-Discovery Meta-Tools

Instead of injecting 1,029 endpoint schemas into your LLM context window, Tikin MCP exposes **4 focused meta-tools**:

| Tool | Purpose |
| --- | --- |
| `tikin_list_platforms` | List all (or `?platforms=` scoped) platforms with endpoint counts and USD price ranges |
| `tikin_search_endpoints` | Search endpoints by `platform`, `keyword`, `body_mode`, or `max_price_usd`, returning required fields, prices, and `recommended` / `fallback_endpoint` hints |
| `tikin_get_endpoint_schema` | Lazily load full parameter definitions, enum values, `body_mode` rules, `usage_hint`, and rate limits |
| `tikin_call_endpoint` | Call `POST /api/v1/<endpoint>` with `body_mode` validation, clean share-URL extraction, and structured recovery hints (`charged`, `retryable`, `error_category`, `suggested_fallback`, `batch_backoff_seconds`) |

### Supported Platforms (23 Platforms · 1,029 Endpoints)

| Platform | 中文名 | Endpoints | Starting Price | Scoped MCP URL | Docs & JSON |
| --- | --- | ---: | ---: | --- | --- |
| [Douyin](https://tikin.net/en/platforms/douyin.html) | [抖音](https://tikin.net/platforms/douyin.html) | 318 | $0.001/call | `https://console.tikin.net/mcp?platforms=douyin` | [EN](https://tikin.net/en/platforms/douyin.html) · [中文](https://tikin.net/platforms/douyin.html) · [JSON](https://tikin.net/catalog/platforms/douyin.json) |
| [TikTok](https://tikin.net/en/platforms/tiktok.html) | [TikTok](https://tikin.net/platforms/tiktok.html) | 163 | Free/call | `https://console.tikin.net/mcp?platforms=tiktok` | [EN](https://tikin.net/en/platforms/tiktok.html) · [中文](https://tikin.net/platforms/tiktok.html) · [JSON](https://tikin.net/catalog/platforms/tiktok.json) |
| [Instagram](https://tikin.net/en/platforms/instagram.html) | [Instagram](https://tikin.net/platforms/instagram.html) | 93 | $0.001/call | `https://console.tikin.net/mcp?platforms=instagram` | [EN](https://tikin.net/en/platforms/instagram.html) · [中文](https://tikin.net/platforms/instagram.html) · [JSON](https://tikin.net/catalog/platforms/instagram.json) |
| [Bilibili](https://tikin.net/en/platforms/bilibili.html) | [哔哩哔哩](https://tikin.net/platforms/bilibili.html) | 88 | $0.001/call | `https://console.tikin.net/mcp?platforms=bilibili` | [EN](https://tikin.net/en/platforms/bilibili.html) · [中文](https://tikin.net/platforms/bilibili.html) · [JSON](https://tikin.net/catalog/platforms/bilibili.json) |
| [Weibo](https://tikin.net/en/platforms/weibo.html) | [微博](https://tikin.net/platforms/weibo.html) | 56 | $0.001/call | `https://console.tikin.net/mcp?platforms=weibo` | [EN](https://tikin.net/en/platforms/weibo.html) · [中文](https://tikin.net/platforms/weibo.html) · [JSON](https://tikin.net/catalog/platforms/weibo.json) |
| [RedNote](https://tikin.net/en/platforms/xiaohongshu.html) | [小红书](https://tikin.net/platforms/xiaohongshu.html) | 45 | Free/call | `https://console.tikin.net/mcp?platforms=xiaohongshu` | [EN](https://tikin.net/en/platforms/xiaohongshu.html) · [中文](https://tikin.net/platforms/xiaohongshu.html) · [JSON](https://tikin.net/catalog/platforms/xiaohongshu.json) |
| [Zhihu](https://tikin.net/en/platforms/zhihu.html) | [知乎](https://tikin.net/platforms/zhihu.html) | 41 | $0.001/call | `https://console.tikin.net/mcp?platforms=zhihu` | [EN](https://tikin.net/en/platforms/zhihu.html) · [中文](https://tikin.net/platforms/zhihu.html) · [JSON](https://tikin.net/catalog/platforms/zhihu.json) |
| [Kuaishou](https://tikin.net/en/platforms/kuaishou.html) | [快手](https://tikin.net/platforms/kuaishou.html) | 38 | $0.001/call | `https://console.tikin.net/mcp?platforms=kuaishou` | [EN](https://tikin.net/en/platforms/kuaishou.html) · [中文](https://tikin.net/platforms/kuaishou.html) · [JSON](https://tikin.net/catalog/platforms/kuaishou.json) |
| [YouTube](https://tikin.net/en/platforms/youtube.html) | [YouTube](https://tikin.net/platforms/youtube.html) | 34 | Free/call | `https://console.tikin.net/mcp?platforms=youtube` | [EN](https://tikin.net/en/platforms/youtube.html) · [中文](https://tikin.net/platforms/youtube.html) · [JSON](https://tikin.net/catalog/platforms/youtube.json) |
| [X / Twitter](https://tikin.net/en/platforms/twitter.html) | [X / Twitter](https://tikin.net/platforms/twitter.html) | 25 | $0.001/call | `https://console.tikin.net/mcp?platforms=twitter` | [EN](https://tikin.net/en/platforms/twitter.html) · [中文](https://tikin.net/platforms/twitter.html) · [JSON](https://tikin.net/catalog/platforms/twitter.json) |
| [Reddit](https://tikin.net/en/platforms/reddit.html) | [Reddit](https://tikin.net/platforms/reddit.html) | 24 | $0.001/call | `https://console.tikin.net/mcp?platforms=reddit` | [EN](https://tikin.net/en/platforms/reddit.html) · [中文](https://tikin.net/platforms/reddit.html) · [JSON](https://tikin.net/catalog/platforms/reddit.json) |
| [Pipixia](https://tikin.net/en/platforms/pipixia.html) | [皮皮虾](https://tikin.net/platforms/pipixia.html) | 17 | $0.001/call | `https://console.tikin.net/mcp?platforms=pipixia` | [EN](https://tikin.net/en/platforms/pipixia.html) · [中文](https://tikin.net/platforms/pipixia.html) · [JSON](https://tikin.net/catalog/platforms/pipixia.json) |
| [Lemon8](https://tikin.net/en/platforms/lemon8.html) | [Lemon8](https://tikin.net/platforms/lemon8.html) | 16 | $0.001/call | `https://console.tikin.net/mcp?platforms=lemon8` | [EN](https://tikin.net/en/platforms/lemon8.html) · [中文](https://tikin.net/platforms/lemon8.html) · [JSON](https://tikin.net/catalog/platforms/lemon8.json) |
| [LinkedIn](https://tikin.net/en/platforms/linkedin.html) | [LinkedIn](https://tikin.net/platforms/linkedin.html) | 13 | Free/call | `https://console.tikin.net/mcp?platforms=linkedin` | [EN](https://tikin.net/en/platforms/linkedin.html) · [中文](https://tikin.net/platforms/linkedin.html) · [JSON](https://tikin.net/catalog/platforms/linkedin.json) |
| [WeChat Channels](https://tikin.net/en/platforms/wechat_channels.html) | [微信视频号](https://tikin.net/platforms/wechat_channels.html) | 12 | $0.010/call | `https://console.tikin.net/mcp?platforms=wechat_channels` | [EN](https://tikin.net/en/platforms/wechat_channels.html) · [中文](https://tikin.net/platforms/wechat_channels.html) · [JSON](https://tikin.net/catalog/platforms/wechat_channels.json) |
| [WeChat MP](https://tikin.net/en/platforms/wechat_mp.html) | [微信公众号](https://tikin.net/platforms/wechat_mp.html) | 11 | $0.010/call | `https://console.tikin.net/mcp?platforms=wechat_mp` | [EN](https://tikin.net/en/platforms/wechat_mp.html) · [中文](https://tikin.net/platforms/wechat_mp.html) · [JSON](https://tikin.net/catalog/platforms/wechat_mp.json) |
| [Threads](https://tikin.net/en/platforms/threads.html) | [Threads](https://tikin.net/platforms/threads.html) | 10 | $0.002/call | `https://console.tikin.net/mcp?platforms=threads` | [EN](https://tikin.net/en/platforms/threads.html) · [中文](https://tikin.net/platforms/threads.html) · [JSON](https://tikin.net/catalog/platforms/threads.json) |
| [Telegram](https://tikin.net/en/platforms/telegram.html) | [Telegram](https://tikin.net/platforms/telegram.html) | 7 | $0.001/call | `https://console.tikin.net/mcp?platforms=telegram` | [EN](https://tikin.net/en/platforms/telegram.html) · [中文](https://tikin.net/platforms/telegram.html) · [JSON](https://tikin.net/catalog/platforms/telegram.json) |
| [Toutiao](https://tikin.net/en/platforms/toutiao.html) | [今日头条](https://tikin.net/platforms/toutiao.html) | 7 | $0.001/call | `https://console.tikin.net/mcp?platforms=toutiao` | [EN](https://tikin.net/en/platforms/toutiao.html) · [中文](https://tikin.net/platforms/toutiao.html) · [JSON](https://tikin.net/catalog/platforms/toutiao.json) |
| [Xigua Video](https://tikin.net/en/platforms/xigua.html) | [西瓜视频](https://tikin.net/platforms/xigua.html) | 7 | $0.001/call | `https://console.tikin.net/mcp?platforms=xigua` | [EN](https://tikin.net/en/platforms/xigua.html) · [中文](https://tikin.net/platforms/xigua.html) · [JSON](https://tikin.net/catalog/platforms/xigua.json) |
| [WeChat Search](https://tikin.net/en/platforms/wechat_search.html) | [微信搜索](https://tikin.net/platforms/wechat_search.html) | 2 | $0.010/call | `https://console.tikin.net/mcp?platforms=wechat_search` | [EN](https://tikin.net/en/platforms/wechat_search.html) · [中文](https://tikin.net/platforms/wechat_search.html) · [JSON](https://tikin.net/catalog/platforms/wechat_search.json) |
| [Hybrid Parser](https://tikin.net/en/platforms/hybrid.html) | [通用解析](https://tikin.net/platforms/hybrid.html) | 1 | $0.001/call | `https://console.tikin.net/mcp?platforms=hybrid` | [EN](https://tikin.net/en/platforms/hybrid.html) · [中文](https://tikin.net/platforms/hybrid.html) · [JSON](https://tikin.net/catalog/platforms/hybrid.json) |
| [iOS Shortcut](https://tikin.net/en/platforms/ios_shortcut.html) | [iOS 快捷指令](https://tikin.net/platforms/ios_shortcut.html) | 1 | Free/call | `https://console.tikin.net/mcp?platforms=ios_shortcut` | [EN](https://tikin.net/en/platforms/ios_shortcut.html) · [中文](https://tikin.net/platforms/ios_shortcut.html) · [JSON](https://tikin.net/catalog/platforms/ios_shortcut.json) |

---

### 中文快速说明

本仓库提供 Tikin 远程 Streamable HTTP MCP 服务（`https://console.tikin.net/mcp`）的公开客户端配置、4 个渐进发现元工具说明、MCP 目录申报描述文件与 23 平台完整索引。支持通过 `?platforms=` 按需限定可见平台，所有请求均使用 `Authorization: Bearer <TIKIN_API_KEY>` 请求头鉴权。详见 [调用指南](https://tikin.net/guide.html#mcp) 与 [接口价格目录](https://tikin.net/pricing.html)。
