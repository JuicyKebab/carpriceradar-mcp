# CarPriceRadar MCP server

[![M8ven Score](https://m8ven.ai/badge/mcp/juicykebab/carpriceradar-mcp)](https://m8ven.ai/mcp/juicykebab/carpriceradar-mcp?s=readme)

A hosted [Model Context Protocol](https://modelcontextprotocol.io/) server that gives AI assistants live access to airport car-rental logistics: on-airport fees, concession/customer-facility charges, peak season, climate, and drive distances — the real pickup details booking pages skip.

Data from [CarPriceRadar](https://carpriceradar.com) — 50+ airports across the US, UK and Europe.

- **Endpoint:** `https://carpriceradar.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (public, read-only)

## Install

Claude Code:

```bash
claude mcp add --transport http carpriceradar https://carpriceradar.com/mcp
```

Any MCP client that supports Streamable HTTP: point it at `https://carpriceradar.com/mcp`.

```json
{
  "mcpServers": {
    "carpriceradar": {
      "transport": "http",
      "url": "https://carpriceradar.com/mcp"
    }
  }
}
```

## Tools

| Tool | What it does |
|------|--------------|
| `get_airport` | Car-rental logistics for an airport (by IATA code or slug): on-airport surcharges and concession/facility fees, peak season, climate, nearby drive distances, supplier list, money-saving tips, and a link to its CarPriceRadar page. |
| `list_airports` | List all covered airports with IATA code and city. |

## Example

> "I'm renting a car at LAX — what fees should I expect and when is it busiest?"

The assistant calls `get_airport` (code: LAX) and tells the user about the 11.11% concession recovery fee plus the ~$9/day customer facility charge, that July–August are peak, and links to the LAX page on carpriceradar.com.

## Notes

- Read-only. No account, no API key.
- Fee figures are the airport's published/known charges; verify at the counter for your dates.

## About

Built and maintained by [CarPriceRadar](https://carpriceradar.com) — compare car-rental prices by airport and see the real pickup logistics before you book.

## License

MIT — see [LICENSE](LICENSE).
