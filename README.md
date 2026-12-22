# I've Been Map MCP Server (`com.ivebeenmap/travel-map`)

Official Model Context Protocol (MCP) server for [I've Been Map](https://ivebeenmap.com/) — turn natural-language travel histories, country/city lists, and share links into interactive 2D world maps and 3D globes, Earth's land area % statistics, regional milestone reports, and side-by-side map comparisons.

- **Website:** [https://ivebeenmap.com/](https://ivebeenmap.com/)
- **Documentation & Live Endpoint Tester:** [https://ivebeenmap.com/mcp-server/](https://ivebeenmap.com/mcp-server/)
- **Remote Endpoint (Streamable HTTP, Authless):** `https://ivebeenmap.com/mcp`
- **SEP-2127 Server Card:** [https://ivebeenmap.com/.well-known/mcp/server-card.json](https://ivebeenmap.com/.well-known/mcp/server-card.json)
- **Official MCP Registry Name:** `com.ivebeenmap/travel-map` (see [`server.json`](./server.json))

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http ivebeenmap https://ivebeenmap.com/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "ivebeenmap": {
      "url": "https://ivebeenmap.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "ivebeenmap": {
      "type": "http",
      "url": "https://ivebeenmap.com/mcp"
    }
  }
}
```

### Claude Desktop / Claude.ai
- **Claude.ai / Claude Desktop Custom Connector:** paste `https://ivebeenmap.com/mcp` directly (no authentication or API key required).
- **Or via `claude_desktop_config.json`:**
```json
{
  "mcpServers": {
    "ivebeenmap": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://ivebeenmap.com/mcp"]
    }
  }
}
```

---

## Capabilities

### Tools (7, all read-only & idempotent)
| Tool | Purpose |
| :--- | :--- |
| `create_travel_map` | Parse freeform travel notes or structured arrays across 4 statuses (`visited`, `lived`, `passed`, `bucketlist`) into live `ivebeenmap.com` URLs (auto `?z=1.<lzw>` compression), footprint stats, and optional `?embed=1` iframe / GitHub README badge. |
| `analyze_travel_map` | Decode any `ivebeenmap.com` share link, query string, compact `?z=` URL, or JSON backup into countries %, Earth's land area %, 7 continents, 4 hemispheres, latitude extremes, Capital Gap Radar, max city span (km), and explorer badges. |
| `compare_travel_maps` | Compare two `ivebeenmap.com` URLs side by side: shared countries/cities, unique places, Jaccard similarity %, shared bucket-list overlap, and a merged combined map URL. |
| `search_places` | Search across 250 ISO territories, 12,999 GeoNames cities (with per-country shard lookup), 246 world capitals, and 337 sub-national regions across 11 countries. |
| `get_region_progress` | Compute regional breakdown, milestones, missing units, and live map URL for US 50 states, US+Canada, Europe (+29 Schengen), China (34), Japan (47), UK (93), Canada (13), Mexico (32), Italy (20), France (13), Spain (17+2), Germany (16), Australia (8), and World Capitals. |
| `check_travel_counting_rules` | Compare UN 193 vs UN 195 vs ISO 250 vs TCC 330 standards, airport layover & cruise rules, verify individual territory classification, or fetch curated unvisited destination ideas. |
| `list_supported_maps` | List all interactive world, regional, checklist, printable, and guide routes on `ivebeenmap.com`. |

### Resources (2)
- `ivebeenmap://catalog/maps` — Complete JSON catalog of all interactive maps and guides.
- `ivebeenmap://datasets/summary` — Dataset boundaries, URL parameter encoding spec, and counting standards.

### Prompts (2)
- `map_my_travels` — Guided prompt turning rough travel notes into a clickable map & travel footprint card.
- `plan_next_milestone` — Guided prompt analyzing a map URL and Capital Gap Radar to suggest trips for the next rank.

---

## About I've Been Map

[I've Been Map](https://ivebeenmap.com/) is a free, zero-sign-up interactive travel tracker for mapping every country and city you have visited, lived in, or transited through. Switch between a 2D world map and an interactive 3D globe, track continent progress and total Earth land area percentage, unlock travel milestones, and export or share your travel map.

## Support & Links
- **Homepage:** [https://ivebeenmap.com/](https://ivebeenmap.com/)
- **MCP Server Docs:** [https://ivebeenmap.com/mcp-server/](https://ivebeenmap.com/mcp-server/)
- **Contact:** support@ivebeenmap.com
