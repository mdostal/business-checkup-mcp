# Business Checkup MCP server

<img src="logo.png" alt="Business Checkup by Dostal Technology" width="120" align="right">

**Business Checkup by Dostal Technology**: outside-in business case study: rivals, their prices, whether AI names it, what to fix first.

This is a remote MCP server. There is nothing to install or run: connect your MCP client to the URL below. This repository holds only the connection docs, the registry manifest ([`server.json`](server.json)) and the logo.

| | |
| --- | --- |
| Endpoint | `https://audit.mdostal.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None (an order's `status_token` is passed as a tool argument) |
| MCP Registry name | `com.mdostal.audit/reports` (version 1.0.1) |
| Website | https://audit.mdostal.com |
| Agent docs | https://audit.mdostal.com/llms.txt, [OpenAPI 3.1](https://audit.mdostal.com/openapi.json) |
| Glama | https://glama.ai/mcp/connectors/com.mdostal.audit/reports |
| Contact | audit@mdostal.com |

## What it does

Business Checkup is an outside-in business case study of one business: who its rivals are and what they charge, whether ChatGPT and other AI assistants name it, how its website and local listings hold up, and what to fix first. It reads only what is public, the way a customer or a competitor would. Every finding carries its evidence tag, and verified facts (Part 1) and judgments (Part 2) are never blended. Delivery is a short brief plus the full PDF.

An agent can quote, order and follow a report with no account. A person pays on Stripe Checkout; nothing runs before payment.

## Prices

Free:

- `list_offers` and `quote`: prices and exact quotes.
- `request_site_check`: a quick automatic check of a website. The address given gets an email to confirm the request; once confirmed, up to 3 findings are emailed to it. No payment.
- `get_status`: follow an order.

Paid reports:

- **Starter: $49.** The website and local position, a short brief with up to 10 things to act on, then the full PDF.
- **Full: $150.** Every section: competitors, posted prices, AI answers, market position and the website, with the brief and the full PDF.
- Single sections from $12 (quote a selection with `quote`).

Current prices, sales and terms: https://audit.mdostal.com (and live from `list_offers`).

## Connect

### Claude Code

```sh
claude mcp add --transport http business-checkup https://audit.mdostal.com/mcp
```

Or in `.mcp.json`:

```json
{
  "mcpServers": {
    "business-checkup": {
      "type": "http",
      "url": "https://audit.mdostal.com/mcp"
    }
  }
}
```

### Claude Desktop and claude.ai

Settings > Connectors > Add custom connector. Name: `Business Checkup`, URL: `https://audit.mdostal.com/mcp`. No sign-in is needed.

If your Claude Desktop build only reads `claude_desktop_config.json` (stdio servers), bridge the remote URL with `mcp-remote`:

```json
{
  "mcpServers": {
    "business-checkup": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://audit.mdostal.com/mcp"]
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "business-checkup": {
      "url": "https://audit.mdostal.com/mcp"
    }
  }
}
```

### Cline

MCP Servers > Remote Servers: name `business-checkup`, URL `https://audit.mdostal.com/mcp`, transport Streamable HTTP. Or in `cline_mcp_settings.json`:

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

### VS Code

```json
{
  "servers": {
    "business-checkup": {
      "type": "http",
      "url": "https://audit.mdostal.com/mcp"
    }
  }
}
```

## Tools

From `tools/list` on the live server (version 1.0.1):

| Tool | What it does |
| --- | --- |
| `list_offers` | What can be bought and at what price: the Starter and Full reports, each section priced alone, any sale in force, the terms version an order must accept, and `settings_version_id`. |
| `quote` | The exact price of a selection, line by line, with an optional promotion code. |
| `request_site_check` | A quick automatic check of a business website. The address given gets a confirmation email first; then up to 3 findings are emailed to it (never returned in the tool answer). Free. |
| `create_order` | Creates an order and returns the Stripe Checkout link a person opens to pay. Takes no payment itself; nothing runs before payment. Returns `sale_id` and `status_token`. |
| `get_status` | Where an order is (payment, research, review, delivered), the business found, the intake state, the usual delivery date and `next_actions`. |
| `confirm_business` | After payment: confirm the business the order is about (confirm, pick a candidate, or give its website). |
| `get_context` | After payment: the intake view, with answers prefilled from the business site and the questions to answer first. |
| `submit_context` | Optional: what the business sells, where, its goals, known competitors, links and notes. |
| `start_report` | Starts the paid report once the business is confirmed, with the saved context or with defaults. |
| `get_report_links` | Once delivered: links to the report and brief PDFs, valid 15 minutes. The report is also emailed. |

Flow: `list_offers` -> `quote` -> `create_order` -> a person pays at `checkout_url` -> `get_status` -> its `next_actions` (`confirm_business`, `get_context`, `submit_context`, `start_report`) -> `get_report_links`.

## Try it on Glama

The [Glama listing](https://glama.ai/mcp/connectors/com.mdostal.audit/reports) shows the tools, their quality score and endpoint health, and lets you try the server in the browser.

## Policies

[Terms](https://audit.mdostal.com/terms) · [Privacy](https://audit.mdostal.com/privacy) · [Refunds](https://audit.mdostal.com/refunds) · [Support](https://audit.mdostal.com/support)

## License

The docs in this repository are MIT licensed (see [LICENSE](LICENSE)). The server itself is a hosted service operated by Dostal Technology LLC.
