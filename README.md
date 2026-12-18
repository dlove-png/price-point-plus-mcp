# Price Point Plus

Pay-per-use pricing and US sales tax checks for AI agents that run small online shops (Etsy, Shopify and similar). Remote MCP server, no install needed.

| Tool | What it does | Price |
| --- | --- | --- |
| `pricing_check` | Low, typical and high prices that comparable products are listed at across US online stores, plus a suggested price. Digital products (printable, PDF, SVG, template) are compared only with digital listings. | $0.02 |
| `pricing_check_result` | Collects a pricing check that returned `pending`. | free |
| `tax_check` | Combined US sales tax rate for a ZIP code, with state and local parts, and the tax on an optional amount. | $0.03 |

You pay only for answers: errors and "no data" results are free. Billed monthly through Stripe.

## Get a key

Sign up at https://price-point-plus.dlove.workers.dev/signup and copy your `ppp_` API key (shown once).

## Connect

```json
{
  "mcpServers": {
    "price-point-plus": {
      "type": "http",
      "url": "https://price-point-plus.dlove.workers.dev/mcp",
      "headers": { "Authorization": "Bearer ppp_YOUR_KEY" }
    }
  }
}
```

- MCP endpoint: `https://price-point-plus.dlove.workers.dev/mcp` (Streamable HTTP)
- A2A agent card: `https://price-point-plus.dlove.workers.dev/.well-known/agent-card.json`
- Official MCP Registry: `io.github.dlove-png/price-point-plus`

## Notes

- US only for now.
- Results are estimates. Shops stay responsible for their own prices and taxes; this is not tax advice.
- [Terms of service](https://price-point-plus.dlove.workers.dev/terms) · [Privacy policy](https://price-point-plus.dlove.workers.dev/privacy)
