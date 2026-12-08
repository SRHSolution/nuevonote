# Claude Code

Check `claude --version`, `claude mcp --help`, and `claude mcp list`. Inspect any existing `nuevonote` entry with `claude mcp get nuevonote` without exposing credentials. If absent, register at user scope:

```sh
claude mcp add --transport http --scope user nuevonote https://mcp.nuevonote.com
claude mcp list
```

Use the interactive `/mcp` menu to authenticate, or `claude mcp login nuevonote` if the installed version supports it. Complete browser consent, then use `/mcp` to check server state and available tools. User configuration is normally stored in `~/.claude.json`; prefer the CLI to editing it manually. Resolve project-level shadowing without overwriting unrelated configuration. Invoke `list_workspaces` in the connected session.

Source: https://code.claude.com/docs/en/mcp
