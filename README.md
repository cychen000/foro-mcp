# Foro Agentic Commerce MCP Server (`com.useforo/commerce`)

[![AI Readiness](https://api.useforo.com/v1/score/useforo.com?format=svg)](https://useforo.com)

Remote Model Context Protocol (MCP) server for cross-store product search, software plan comparison, and 0%-commission direct merchant checkout across independent brands and software apps connected to [Foro](https://useforo.com).

- **Official MCP Registry ID**: `com.useforo/commerce`
- **Streamable HTTP Endpoint**: `https://api.useforo.com/mcp`
- **Discovery Manifest**: `https://useforo.com/.well-known/mcp.json`
- **OpenAPI 3.1 Specification**: `https://api.useforo.com/openapi.json`
- **Developer Documentation**: `https://docs.useforo.com`
- **Authentication**: None required for product discovery and attributed direct checkout handoff

---

## Why Use This MCP Server

Most independent online stores and software apps lack machine-readable inventory and direct checkout endpoints for AI shopping assistants. When a buyer asks an AI agent for a product by category and budget (for example, *"find a waterproof trail running shoe under $160 currently in stock"*), Foro lets any MCP client query live inventory across connected storefronts and generate a 0%-commission official checkout link in two tool calls.

- **No local installation or API keys required**: Hosted over JSON-RPC 2.0 Streamable HTTP on Cloudflare Workers across 300+ global edge locations.
- **Category and budget blind search**: Query by product category, feature keywords, price ceiling, and live stock status without needing a specific store domain upfront.
- **Non-custodial direct checkout**: Buyers pay the merchant directly through their official Shopify, WooCommerce, Stripe, or smart OS app checkout link with 0% Foro transaction take-rate.

---

## Exposed MCP Tools

### 1. `discover_products_across_stores`
Search live products and software plans across all AI-discoverable merchants on Foro.

| Argument | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `query` | `string` | Yes | Product category, use case, or feature keywords (e.g. `"waterproof trail shoe"`, `"camping lantern"`, `"offline voice notes app"`). |
| `max_price` | `number` | No | Maximum price ceiling in USD. |
| `in_stock_only` | `boolean` | No | Only return items currently in stock (`true` by default). |
| `limit` | `number` | No | Number of results to return (`1` to `25`, default `10`). |

### 2. `create_direct_checkout`
Generate an attributed 0%-commission direct merchant checkout URL (or smart iOS / Android / Web app download link) for a selected variant.

| Argument | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `store_slug` | `string` | Yes | The `store_slug` returned by `discover_products_across_stores`. |
| `variant_id` | `string` | Yes | The `selected_variant.variant_id` returned by `discover_products_across_stores`. |
| `quantity` | `number` | No | Units to purchase (default `1`). |

---

## Quick Setup

### Claude Code CLI
```bash
claude mcp add --transport http foro-commerce https://api.useforo.com/mcp
```

### Cursor / Windsurf / Streamable HTTP MCP Clients
Add to `~/.cursor/mcp.json` (or your MCP client config):

```json
{
  "mcpServers": {
    "foro-commerce": {
      "url": "https://api.useforo.com/mcp"
    }
  }
}
```

### Claude Desktop (via `mcp-remote` bridge)
Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "foro-commerce": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.useforo.com/mcp"]
    }
  }
}
```

### Direct JSON-RPC 2.0 Verification (`cURL`)
```bash
curl -s -X POST https://api.useforo.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "discover_products_across_stores",
      "arguments": {
        "query": "waterproof trail",
        "max_price": 165,
        "in_stock_only": true
      }
    }
  }'
```

---

## Single-Store Dedicated MCP Servers

Every individual merchant or app connected on [useforo.com/connect](https://useforo.com/connect) also receives a dedicated per-store MCP server at:

```text
https://api.useforo.com/mcp/{store_slug}
```

Single-store MCP endpoints additionally expose store-specific shipping, warranty, and return policies (`get_store_policies`) alongside catalog search and dual-rail checkout.

---

## Links & Contact

- **Homepage & Free 8-Second Readiness Audit**: [https://useforo.com](https://useforo.com)
- **Developer Docs & Interactive API Runner**: [https://docs.useforo.com](https://docs.useforo.com)
- **Single-File LLM Context Pack**: [https://docs.useforo.com/llms-full.txt](https://docs.useforo.com/llms-full.txt)
- **Security & Non-Custodial Architecture**: [https://useforo.com/security](https://useforo.com/security)

## License

MIT License (client configuration, schemas, and documentation).
