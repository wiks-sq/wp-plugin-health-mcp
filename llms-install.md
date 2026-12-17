# Installing WP Plugin Health in Cline

WP Plugin Health is a hosted (remote) MCP server. There is nothing to clone, build or run, and no API key.

1. Open Cline's MCP settings file, `cline_mcp_settings.json` (in the Cline extension: MCP Servers > Configure MCP Servers; Cline CLI: `<data dir>/settings/cline_mcp_settings.json`). Create it if it does not exist.
2. Add this entry inside `mcpServers`, keeping any servers already there:

```json
{
  "mcpServers": {
    "wp-plugin-health": {
      "type": "streamableHttp",
      "url": "https://wpplugins.marginnotes.me/mcp"
    }
  }
}
```

The `type` must be `streamableHttp` (not `sse`).

3. Verify: the server should list these tools: `plugin_health`, `audit_plugins`, `find_alternatives`, `find_neglected`.
4. Try it: "Use wp-plugin-health to check whether contact-form-7 is still maintained"

Free, no account.
