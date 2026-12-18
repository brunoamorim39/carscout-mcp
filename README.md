# CarScout MCP Server

Remote Model Context Protocol (MCP) server for US and Brazilian used-car market pricing snapshots, NHTSA VIN decoding, NHTSA safety recalls and complaints, and CarScout daily US dealer-listing alerts.

CarScout (`usecarscout.com`, built by Gupler LLC) is a US dealer-listing monitor that checks your exact car spec or VIN every day and sends new matches and price drops in one daily email.

- **Remote MCP endpoint (Streamable HTTP):** `https://mcp.usecarscout.com/mcp`
- **Server Card:** `https://mcp.usecarscout.com/mcp/server-card`
- **Developer Docs:** `https://usecarscout.com/docs`
- **OpenAPI Spec:** `https://usecarscout.com/openapi.json`
- **Setup Guide:** `https://usecarscout.com/tools/mcp`
- **Website:** `https://usecarscout.com`
- **Claude Plugin:** [brunoamorim39/carscout-claude-plugin](https://github.com/brunoamorim39/carscout-claude-plugin)

## Public tools (no credentials required)

- `get_market_data`: Dated US dealer listing count, average asking price, 50,000-mile mileage band, NHTSA recalls, and EPA fuel economy for a make, model, and year.
- `get_br_market_data`: Brazilian mean asking prices in BRL, listing counts, and mileage bands for a model, with separate breakdowns by year and state.
- `decode_vin`: Decode a 17-character VIN into make, model, year, engine, transmission, drivetrain, body style, and manufacturer via NHTSA.
- `check_recalls`: Look up NHTSA safety recall campaigns and consumer complaints by make, model, and year.

## Account tools (active CarScout plan + OAuth or API key)

Account tools require an active CarScout Search Pass ($19 one-time for 30 days, $49 one-time for 90 days; both expire automatically) or Annual plan ($99/year; extra scouts $25/year). Every plan includes 3 active scouts. Sign in via OAuth 2.1 in supported MCP clients, or generate an API key in Settings > Account at `https://usecarscout.com/settings`.

- `create_scout`, `list_scouts`, `get_scout`, `update_scout`, `delete_scout`
- `get_alerts`, `dismiss_alert`, `check_limits`, `submit_feedback`, `send_feedback`

Scouts check US dealer listings roughly every 24 hours and send one daily email digest of new matches and price drops.

## Quick setup

### Public tools only (no auth)

```json
{
  "mcpServers": {
    "carscout": {
      "url": "https://mcp.usecarscout.com/mcp"
    }
  }
}
```

### With API key (includes scout & alert tools)

```json
{
  "mcpServers": {
    "carscout": {
      "url": "https://mcp.usecarscout.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_CARSCOUT_API_KEY"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http carscout https://mcp.usecarscout.com/mcp
```

Works with Claude Desktop, Claude Code, Cursor, Codex, Windsurf, Cline, and any client supporting MCP Streamable HTTP.

## Verify with curl

```bash
curl -sS https://mcp.usecarscout.com/mcp/server-card
```

## Privacy and support

- Privacy policy: https://usecarscout.com/privacy
- Terms: https://usecarscout.com/terms
- Support: support@usecarscout.com

## License

MIT
