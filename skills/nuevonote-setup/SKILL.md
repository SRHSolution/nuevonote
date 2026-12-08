---
name: nuevonote-setup
description: Connect, configure, authenticate, and verify the NuevoNote remote MCP server in Cursor, Claude Code, Codex, Gemini CLI, or another compatible AI agent. Use when a user asks to set up, install, reconnect, diagnose, or verify NuevoNote MCP access or connect their NuevoNote account. Preserve existing settings and use the client's native OAuth flow.
---
# NuevoNote setup

Endpoint: `https://mcp.nuevonote.com` (Streamable HTTP, OAuth). Preferred server name: `nuevonote`. Default scope: user/global. Do not append `/mcp` to this endpoint.

1. Identify the current agent, OS, execution environment, home directory, installed executable and version. If several agents are installed, configure only the current one or the one explicitly requested. Read the matching reference below and check the installed CLI's help before executing commands.
2. Inspect existing MCP registration without printing credentials. Prefer the native MCP management CLI; otherwise parse and merge the native configuration, preserving all unrelated keys and servers. Back up an existing configuration locally before editing; protect any backup containing credentials. If the existing name points to a different service, ask before replacing it. If it already points to the official endpoint, reuse it. Respect managed policies and approval prompts.
3. Register the endpoint at user scope unless the user requests project scope. Use Streamable HTTP, not stdio or SSE. Never store OAuth tokens, passwords or client secrets in the repository or prompt. Do not invent client IDs or scopes. Use the client's built-in OAuth discovery and authorization. Ask the user to complete browser sign-in and consent if needed; never collect their password or authorization code in chat. If the client needs an interactive command that cannot be invoked by the agent, give that exact command and resume verification once the user completes it.
4. Enable only the target server if needed. Refresh MCP discovery or start a new session if required. Check the registered URL, scope, server status, and discovered tool names/count. A successful registration is not proof of authentication.
5. Invoke the NuevoNote `list_workspaces` tool (or its client-namespaced equivalent) with no arguments. This is a read-only verification. If available, query `get_capabilities` for feature availability. Do not create, modify or delete documents to test setup. Confirm with the user that the returned workspace names match their intended account; do not infer an account email from workspace names. Avoid exposing workspace IDs unless requested.
6. Report agent/version, endpoint, config path or scope, OAuth status, connection status, tool count (if visible), workspace verification, and any remaining action. Say **Ready** only after actual successful tool invocation; otherwise say **Configured; authentication/verification pending** or **Blocked**, identifying the exact stage. Never claim a tool count or account identity that was not observed.

## Client references
- [Cursor Agent CLI](references/cursor.md)
- [Claude Code](references/claude-code.md)
- [Codex CLI](references/codex.md)
- [Gemini CLI](references/gemini.md)
- [Troubleshooting](references/troubleshooting.md)

For other agents, consult their official current documentation and require native Streamable HTTP and OAuth support. Do not use an unverified proxy or disable security controls as a workaround. The setup skill can be read and executed directly without permanently installing it; if the user explicitly wants persistent skill installation, use the client's documented skill installation mechanism.
