# Installing the Uppinger MCP server in Cline

Uppinger is a hosted remote MCP server. Nothing needs to be built or installed locally.

- Endpoint (Streamable HTTP): `https://uppinger.com/mcp`
- Auth: optional. Without a key, `check_url`, `check_ssl` and `check_port` work (15 calls per minute, 100 per day per IP). Monitor tools (`list_monitors`, `create_monitor` and the rest) need an Uppinger API key from a Pro pass.

## Steps

1. Open the Cline MCP settings file (`cline_mcp_settings.json`): MCP Servers, Installed, Configure MCP Servers.
2. Add this entry to `mcpServers`:

```json
{
  "mcpServers": {
    "uppinger": {
      "type": "streamableHttp",
      "url": "https://uppinger.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. With an API key, add a header to the same entry:

```json
"headers": { "Authorization": "Bearer YOUR_UPPINGER_API_KEY" }
```

4. Save the file. Cline connects and lists the tools.

## Check

Ask Cline: "Is https://example.com up right now, and when does its SSL certificate expire?"

If the client has no remote MCP support, use the local stdio bridge from the README: `npx -y github:blureshot/uppinger-mcp` (Node 18+).
