# Claude Code

Check `claude --version`, `claude mcp --help`, `claude mcp list` and `claude plugin list`. Look for any entry whose URL is `https://mcp.nuevonote.com` (see SKILL.md step 2) without exposing credentials; `claude mcp get <name>` shows one entry.

## Option A: plugin (recommended)

The plugin adds the MCP server and this setup skill together:

```sh
claude plugin install nuevonote --marketplace SRHSolution/nuevonote
```

That one-step form needs Claude Code 2.1.292 or later. On older versions, or inside a session:

```text
/plugin marketplace add SRHSolution/nuevonote
/plugin install nuevonote@nuevonote
```

Then run `/reload-plugins` or start a new session. The server appears as `plugin:nuevonote:nuevonote` and its tools as `mcp__plugin_nuevonote_nuevonote__<tool>`. Do not also register it with `claude mcp add`.

## Option B: register the server only

```sh
claude mcp add --transport http --scope user nuevonote https://mcp.nuevonote.com
claude mcp list
```

## Sign in and verify

Use the interactive `/mcp` menu, select the NuevoNote server and choose Authenticate (or `claude mcp login <name>` if the installed version supports it). Complete browser sign-in and consent, then use `/mcp` to check server state and available tools. User configuration is normally stored in `~/.claude.json`; prefer the CLI to editing it manually. Resolve project-level shadowing without overwriting unrelated configuration. Invoke `list_workspaces` in the connected session.

Sources: https://code.claude.com/docs/en/mcp and https://code.claude.com/docs/en/plugins/install
