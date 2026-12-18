# Cursor

For the Cursor editor, the user can open this one-click install link; it adds `nuevonote` with the endpoint below (sign in afterwards from Cursor's MCP settings):

https://cursor.com/install-mcp?name=nuevonote&config=eyJ1cmwiOiJodHRwczovL21jcC5udWV2b25vdGUuY29tIn0%3D

## Cursor Agent CLI

Detect `agent` or `cursor-agent` and use the actual installed executable. Check `--version` and `mcp --help`. User settings normally live at `~/.cursor/mcp.json` (Windows: `%USERPROFILE%/.cursor/mcp.json`). Merge this entry into the existing `mcpServers` object:

```json
{"mcpServers":{"nuevonote":{"url":"https://mcp.nuevonote.com"}}}
```

Do not overwrite the whole file if other entries exist. Check project-level `.cursor/mcp.json` for a conflicting same-name entry. For a CLI exposing the following commands:

```sh
agent mcp list
agent mcp login nuevonote
agent mcp list
agent mcp list-tools nuevonote
```

Use `cursor-agent` instead if that is the installed executable. If login must be interactive, start the agent and use `/mcp`, select `nuevonote`, and choose Login. Enable only this server if disabled, using the installed CLI's supported command or menu. Complete browser consent and reopen the session if discovery remains stale. Desktop and CLI sign-in may be separate; some versions also scope sign-in to the project folder. Verify the intended Orca session uses the same OS user, home directory and project context. Do not add `--force` or `--approve-mcps` automatically.

Sources: https://cursor.com/ko/changelog/cli-jan-16-2026 and https://forum.cursor.com/t/cli-agent-cannot-use-mcp-servers-that-are-connected-in-desktop/173367 (Cursor staff guidance; version-dependent).
