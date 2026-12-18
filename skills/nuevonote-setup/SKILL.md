---
name: nuevonote-setup
description: Connect, configure, authenticate, and verify the NuevoNote remote MCP server in Claude Code, Codex, Cursor, Gemini CLI, Claude (web/desktop/mobile), ChatGPT, or another compatible AI agent. Use when a user asks to set up, install, reconnect, diagnose, or verify NuevoNote MCP access or connect their NuevoNote account. Preserve existing settings and use the client's native OAuth flow.
---
# NuevoNote setup

Endpoint: `https://mcp.nuevonote.com` (Streamable HTTP, OAuth). Preferred server name: `nuevonote`. Default scope: user/global. Do not append `/mcp` to this endpoint. Setup page for people: https://nuevonote.com/mcp

1. Identify the current agent, OS, execution environment, home directory, installed executable and version. If several agents are installed, configure only the current one or the one explicitly requested. Read the matching reference below and check the installed CLI's help before executing commands. If the user works in a chat app (Claude web/desktop/mobile, ChatGPT) rather than a CLI agent, follow [apps.md](references/apps.md): those apps are configured by the user, not by an agent.
2. Inspect existing MCP registrations without printing credentials, and look for the endpoint, not only the name:
   - An entry whose URL is `https://mcp.nuevonote.com` (with or without a trailing slash) already is NuevoNote, whatever its name. Reuse it; do not add a second one. Common names: `nuevonote`, `nuevo-remote` (the name NuevoNote's settings screen used before), and in Claude Code `plugin:nuevonote:nuevonote` when the NuevoNote plugin is installed.
   - An entry named `nuevo` that points to `http://127.0.0.1:39300/mcp` (or another localhost port) with a bearer token is the NuevoNote **desktop app's local** MCP server. It is a different, valid connection (it can upload files from this PC). Keep it; never replace or remove it.
   - If the name `nuevonote` points to a different service, ask before replacing it.
   Prefer the native MCP management CLI; otherwise parse and merge the native configuration, preserving all unrelated keys and servers. Back up an existing configuration locally before editing; protect any backup containing credentials. Respect managed policies and approval prompts.
3. Register the endpoint at user scope unless the user requests project scope. Use Streamable HTTP, not stdio or SSE. In Claude Code, installing the plugin (`claude plugin install nuevonote --marketplace SRHSolution/nuevonote`, or `/plugin marketplace add SRHSolution/nuevonote` then `/plugin install nuevonote@nuevonote` inside a session) already registers the server; do not also add it with `claude mcp add`. Never store OAuth tokens, passwords or client secrets in the repository or prompt. Do not invent client IDs or scopes. Use the client's built-in OAuth discovery and authorization (the server supports dynamic client registration). Ask the user to complete browser sign-in and consent if needed; never collect their password or authorization code in chat. If the client needs an interactive command that cannot be invoked by the agent, give that exact command and resume verification once the user completes it.
4. Enable only the target server if needed. Refresh MCP discovery or start a new session if required. Check the registered URL, scope, server status, and discovered tool names/count. A successful registration is not proof of authentication.
5. Invoke the NuevoNote `list_workspaces` tool (or its client-namespaced equivalent) with no arguments. This is a read-only verification. If available, query `get_capabilities` for feature availability. Do not create, modify or delete documents to test setup. Confirm with the user that the returned workspace names match their intended account; do not infer an account email from workspace names. Avoid exposing workspace IDs unless requested.
6. Report agent/version, endpoint, config path or scope, OAuth status, connection status, tool count (if visible), workspace verification, and any remaining action. Say **Ready** only after actual successful tool invocation; otherwise say **Configured; authentication/verification pending** or **Blocked**, identifying the exact stage. Never claim a tool count or account identity that was not observed.

The user can see and revoke every connection in NuevoNote under Settings › MCP › Remote connection › Connected apps.

## Client references
- [Claude Code](references/claude-code.md)
- [Codex CLI](references/codex.md)
- [Cursor](references/cursor.md)
- [Gemini CLI](references/gemini.md)
- [Claude and ChatGPT apps](references/apps.md)
- [Troubleshooting](references/troubleshooting.md)

For other agents, consult their official current documentation and require native Streamable HTTP and OAuth support. Do not use an unverified proxy or disable security controls as a workaround. The setup skill can be read and executed directly without permanently installing it; if the user explicitly wants persistent skill installation, use the client's documented skill installation mechanism.
