# WP Plugin Health: MCP server for WordPress.org plugin risk

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-wiks-sq-wp-plugin-health-mcp-55c6b563/badge.svg)](https://www.tensorblock.co/mcp/servers/github-wiks-sq-wp-plugin-health-mcp-55c6b563)

Ask your AI assistant whether a WordPress plugin is still maintained before you install or recommend it. Scores plugins 0-100 using live data from the public WordPress.org API.

**Endpoint (streamable HTTP):** `https://wpplugins.marginnotes.me/mcp` · [Website](https://wpplugins.marginnotes.me/) · free, no account, 300 calls/day per client

```bash
claude mcp add --transport http wp-plugin-health https://wpplugins.marginnotes.me/mcp
```

Cursor (`mcp.json`): `{"mcpServers":{"wp-plugin-health":{"url":"https://wpplugins.marginnotes.me/mcp"}}}`

| Tool | What it does |
|---|---|
| `plugin_health` | score one plugin: last update, tested-up-to vs current WordPress, support activity, rating |
| `audit_plugins` | up to 25 slugs (e.g. from `wp plugin list`), worst first |
| `find_alternatives` | search a feature, top 20 ranked by health |
| `find_neglected` | popular but neglected plugins for a keyword |

Example: *"Run audit_plugins on every plugin in this site and suggest maintained replacements for any at risk."*

Score: starts at 100; deducts for last update older than 6/12/24 months, tested only on older WordPress, low support resolution, low rating. Stdlib Python, no dependencies: `PORT=8103 python3 server.py`. MIT license. Not affiliated with WordPress.org.

---

Free and open source. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/wikssq) ☕
