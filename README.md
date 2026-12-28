# Uppinger MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-blureshot-uppinger-mcp-429d4b63/badge.svg)](https://www.tensorblock.co/mcp/servers/github-blureshot-uppinger-mcp-429d4b63)

[Uppinger](https://uppinger.com/?utm_source=github&utm_medium=readme&utm_campaign=uppinger-mcp) monitors websites, SSL certificates, TCP ports and hosts from France and sends alerts by email, Telegram, Slack, Discord or webhook. The MCP server runs one-off checks without a key and manages monitors with a Pro pass key.

- **Remote endpoint (Streamable HTTP):** `https://uppinger.com/mcp`
- **Official MCP Registry:** `com.uppinger/uptime-ssl-monitor`
- **API docs:** https://uppinger.com/docs/api/?utm_source=github&utm_medium=readme&utm_campaign=uppinger-mcp
- **Pricing:** https://uppinger.com/pricing/?utm_source=github&utm_medium=readme&utm_campaign=uppinger-mcp
- **Auth:** optional `Authorization: Bearer <Uppinger API key>`. Without a key the free tools work with a daily limit.

## Tools

| Tool | What it does | Key needed |
| --- | --- | --- |
| `check_url` | One HTTP(S) request now: up or down, status code, response time, SSL expiry, optional keyword | No |
| `check_ssl` | Certificate expiry, issuer, names, TLS version, chain trust and hostname match | No |
| `check_port` | One TCP connection to a public host and port, with latency | No |
| `list_monitors` | Monitors of the account with status, 30-day uptime and SSL days left | Yes |
| `get_monitor` | One monitor with its latest checks and incidents | Yes |
| `create_monitor` | Start monitoring a URL, TCP port or host within the plan limit | Yes |
| `run_monitor_check` | Run a monitor check now | Yes |
| `pause_monitor` | Stop checks and alerts | Yes |
| `resume_monitor` | Start checks again | Yes |
| `delete_monitor` | Delete a monitor and its history | Yes |

## Free and paid

Without a key the server returns one-off checks only, 15 per minute and 100 per day per IP; monitors, alerts and history need a pass. Paid products are never returned for free: when a call reaches one, the result includes `paid_options` with the price and the page where a person can buy it.

| Product | Price | What you get |
| --- | --- | --- |
| Pro pass | $5 for 1 year, one time | Monitors with alerts, API key, MCP monitor tools, status page |
| Agency pass | see pricing | More monitors and shorter intervals |

Buy or manage a plan at https://uppinger.com/pricing/?utm_source=github&utm_medium=readme&utm_campaign=uppinger-mcp.

## Connect

### Remote (recommended)

Claude Code:

```bash
claude mcp add --transport http uppinger https://uppinger.com/mcp
# with a key:
claude mcp add --transport http uppinger https://uppinger.com/mcp --header "Authorization: Bearer $UPPINGER_API_KEY"
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "uppinger": {
      "url": "https://uppinger.com/mcp",
      "headers": {
        "Authorization": "Bearer upk_your_key"
      }
    }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "uppinger": {
      "type": "http",
      "url": "https://uppinger.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:uppinger-key}"
      }
    }
  },
  "inputs": [
    {
      "id": "uppinger-key",
      "type": "promptString",
      "description": "Uppinger API key",
      "password": true
    }
  ]
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.uppinger]
url = "https://uppinger.com/mcp"
bearer_token_env_var = "UPPINGER_API_KEY"
```

OpenCode (`opencode.json`):

```json
{
  "mcp": {
    "uppinger": {
      "type": "remote",
      "url": "https://uppinger.com/mcp",
      "headers": {
        "Authorization": "Bearer {env:UPPINGER_API_KEY}"
      }
    }
  }
}
```

Claude (claude.ai, Desktop): Settings, Connectors, Add custom connector, URL `https://uppinger.com/mcp`.

### Gemini CLI

```bash
gemini extensions install https://github.com/blureshot/uppinger-mcp
```

The extension manifest `gemini-extension.json` connects Gemini CLI to the remote endpoint.

### Local stdio (for clients without remote MCP support)

This repository contains a small stdio bridge to the hosted server, built on [mcp-remote](https://github.com/geelen/mcp-remote):

```json
{
  "mcpServers": {
    "uppinger": {
      "command": "npx",
      "args": [
        "-y",
        "github:blureshot/uppinger-mcp"
      ],
      "env": {
        "UPPINGER_API_KEY": "upk_your_key"
      }
    }
  }
}
```

`UPPINGER_API_KEY` is optional. `UPPINGER_MCP_URL` overrides the endpoint.

## Example prompts

- Is https://example.com up right now?
- When does the SSL certificate of example.com expire?
- Create an HTTP monitor for https://example.com/health that looks for the word ok.

## Quick test

```bash
curl -s -X POST https://uppinger.com/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Data and limits

The server is stateless. Checks run from France. Monitor tools act only on monitors of the account that owns the key.

Support: support@uppinger.com

## License

MIT for the code in this repository. The hosted service has its own terms: https://uppinger.com/terms/
