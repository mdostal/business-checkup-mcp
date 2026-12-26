# Installing the Business Checkup MCP server

This is a remote MCP server: there is nothing to clone, build or install, and no API key.

Add this entry to the client's MCP settings (for Cline, `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "business-checkup": {
      "type": "streamableHttp",
      "url": "https://audit.mdostal.com/mcp",
      "disabled": false
    }
  }
}
```

Check it works by calling `list_offers` (free, no arguments). Paid reports need a person to pay at the `checkout_url` that `create_order` returns; nothing runs before payment.
