# Pipe2.ai MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-pipe2-ai-mcp-server-1f585932/badge.svg)](https://www.tensorblock.co/mcp/servers/github-pipe2-ai-mcp-server-1f585932)

Official hosted [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **[Pipe2.ai](https://pipe2.ai)** — a chat-first AI video editor and composable media platform. Connect Claude, ChatGPT, Cursor, VS Code, or any MCP-compatible assistant to edit videos, burn captions, reframe clips to 9:16, dub audio, isolate vocals, generate video, images, voiceovers, music, and sound effects, and manage your assets and credits.

- **Endpoint (Streamable HTTP):** `https://mcp.pipe2.ai/mcp`
- **Authentication:** OAuth 2.1 (automatic dynamic client registration) or Personal Access Token (`Authorization: Bearer YOUR_TOKEN`)
- **Server Card:** [`https://pipe2.ai/.well-known/mcp/server-card.json`](https://pipe2.ai/.well-known/mcp/server-card.json)
- **OAuth Discovery:** [`https://mcp.pipe2.ai/.well-known/oauth-authorization-server`](https://mcp.pipe2.ai/.well-known/oauth-authorization-server)
- **Official MCP Registry:** [`ai.pipe2/mcp`](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai.pipe2)
- **Glama Connector:** [`glama.ai/mcp/connectors/ai.pipe2/mcp`](https://glama.ai/mcp/connectors/ai.pipe2/mcp)
- **Documentation:** [pipe2.ai/docs/mcp/](https://pipe2.ai/docs/mcp/) · [Setup Guide](https://pipe2.ai/mcp)
- **Chrome Extension:** [pipe2.ai/chrome-extension](https://pipe2.ai/chrome-extension)

## Quick Setup

No local process or package installation is required — point your MCP client at `https://mcp.pipe2.ai/mcp`.

### Claude Code

OAuth 2.1 (opens your browser to sign in and approve access):

```bash
claude mcp add --transport http pipe2ai https://mcp.pipe2.ai/mcp
```

Or with a Personal Access Token (PAT) from **Settings → API Keys → Personal Access Tokens**:

```bash
claude mcp add pipe2ai \
  --transport http \
  --url https://mcp.pipe2.ai/mcp \
  --header "Authorization: Bearer YOUR_TOKEN"
```

### Claude Desktop & Claude.ai

- **Web / Desktop Connectors:** Add a custom connector with URL `https://mcp.pipe2.ai/mcp`. OAuth 2.1 handles login automatically.
- **Manual config (`claude_desktop_config.json`):**

```json
{
  "mcpServers": {
    "pipe2ai": {
      "url": "https://mcp.pipe2.ai/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### ChatGPT

Open **Settings → Connectors** (Developer Mode / Custom Connectors), add `https://mcp.pipe2.ai/mcp`, and complete the OAuth 2.1 sign-in prompt. See the step-by-step guide at [pipe2.ai/mcp](https://pipe2.ai/mcp).

### Cursor, VS Code, and Generic `mcp.json`

```json
{
  "mcpServers": {
    "pipe2ai": {
      "url": "https://mcp.pipe2.ai/mcp"
    }
  }
}
```

For clients that do not yet support OAuth 2.1 discovery, include `"headers": { "Authorization": "Bearer YOUR_TOKEN" }`.

## Tools

| Tool | Description |
| --- | --- |
| `edit_video` | Run chat-directed multi-clip video editing, pause cuts, captions, reframing, Video Styles, and iterative revisions. |
| `list_pipelines` | Discover active standalone video, image, audio, 3D, and text pipelines with pricing metadata. |
| `get_pipeline_schema` | Fetch the JSON Schema for a pipeline's required and optional input fields. |
| `request_upload` | Request a presigned upload URL for local files (agents with HTTP PUT access). |
| `import_media` | Import media from a public URL directly into your Pipe2.ai library. |
| `estimate_pipeline_cost` | Preview the credit cost of a pipeline run before starting it. |
| `run_pipeline` | Execute a pipeline and subscribe to real-time status notifications (`notifications/pipeline/status`). |
| `wait_for_pipeline_run` | Wait for a running job to finish and return its output assets. |
| `get_pipeline_run_status` | Poll status and outputs for an existing run. |
| `cancel_pipeline_run` | Cancel an in-progress pipeline run. |

Pipelines are composable: pass output asset IDs from one completed run as inputs to the next.

## Resources

| Resource URI | Description |
| --- | --- |
| `billing://balance` | Current credit balance. |
| `billing://history` | Recent credit transactions and holds. |
| `assets://list` / `assets://list/{type}` | List uploaded and generated media assets. |
| `assets://get/{asset_id}` | Retrieve metadata and URL for a specific asset. |
| `chats://list` / `chats://{conversation_id}` | Browse editing chat threads. |
| `runs://list` / `runs://list/{pipeline_slug}` / `runs://{run_id}` | Inspect pipeline run history and outputs. |
| `styles://list` / `styles://house-style` / `styles://{style_id}` | List reusable Video Styles and your default House Style. |

## Pricing & Credits

Pipe2.ai runs on pay-as-you-go credit packs starting at $4.99 (no subscription required). Credits never expire, failed runs are refunded automatically, and new accounts receive **5 welcome credits** after email verification to test tools and explore the API.

## Related Links

- **Web App:** [pipe2.ai](https://pipe2.ai)
- **Pricing & Cost Calculator:** [pipe2.ai/pricing](https://pipe2.ai/pricing)
- **Chrome Extension:** [Pipe2.ai on Chrome Web Store](https://chromewebstore.google.com/detail/dcbghbfnaadmipaibleepjdadbnknhkn)
- **CLI:** [github.com/pipe2-ai/pipe2-cli](https://github.com/pipe2-ai/pipe2-cli) (`brew install pipe2-ai/tap/pipe2`)
- **SDKs:** [TypeScript](https://github.com/pipe2-ai/sdk-typescript) · [Go](https://github.com/pipe2-ai/sdk-go) · [Python](https://github.com/pipe2-ai/sdk-python) · [Docs](https://pipe2.ai/docs/sdks/)

## License

The documentation and manifest in this repository are licensed under the [Apache License 2.0](LICENSE). The hosted Pipe2.ai service and API are operated at `https://pipe2.ai`.
