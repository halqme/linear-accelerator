# Optional: bundle the Linear MCP server

The plugin does **not** register a Linear MCP server by default. Most setups already
connect Linear (claude.ai connector, `claude mcp add`, Codex `config.toml`, Cursor
settings), and a second registration would duplicate every Linear tool.

If a machine has no Linear connection yet, either connect it the usual way for that
client, or copy one of these files to the plugin root and reinstall:

| Client | File to copy | Copy to |
| -- | -- | -- |
| Claude Code, Codex (legacy manifest) | `claude-codex.mcp.json` | `.mcp.json` (and add `"mcpServers": "./.mcp.json"` to `.codex-plugin/plugin.json`) |
| Agent Plugins clients, Cursor | `agent-plugins.mcp.json` | `mcp.json` |

The server is Linear's hosted MCP (`https://mcp.linear.app/mcp`); it signs in with
OAuth on first use.
