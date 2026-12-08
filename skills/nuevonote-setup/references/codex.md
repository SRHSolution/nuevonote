# Codex CLI

Check `codex --version`, `codex mcp --help`, and `codex mcp list`. Inspect an existing entry with `codex mcp get nuevonote` without exposing credentials. If absent, use:

```sh
codex mcp add nuevonote --url https://mcp.nuevonote.com
codex mcp login nuevonote
codex mcp list
```

Use the browser consent flow. If supported, `codex mcp login nuevonote --no-browser` provides a manual terminal flow for remote sessions; let the user enter the callback URL directly into the CLI, not into chat. Global configuration is normally `~/.codex/config.toml` (or the configured CODEX_HOME). Reopen Codex and use `/mcp` if necessary. Verify `list_workspaces` in the agent session. Do not disable sandbox or approvals.

Sources: https://learn.chatgpt.com/docs/cli/reference and https://learn.chatgpt.com/docs/extend/mcp?surface=cli
