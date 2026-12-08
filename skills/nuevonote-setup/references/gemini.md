# Gemini CLI

Check `gemini --version`, `gemini mcp --help`, and `gemini mcp list`. If absent, register with the native command:

```sh
gemini mcp add --scope user --transport http nuevonote https://mcp.nuevonote.com
gemini mcp list
```

User settings normally live in `~/.gemini/settings.json`; prefer the CLI. Start an interactive Gemini session and run `/mcp auth nuevonote` if authentication is required. Complete browser consent and refresh or restart the session. Check `/mcp` for discovery status and invoke `list_workspaces`. Do not set `trust: true` automatically. If a headless environment cannot receive the OAuth callback, report the limitation and use a supported interactive environment rather than bypassing OAuth.

Source: https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html
