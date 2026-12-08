# NuevoNote Agent Setup

Official NuevoNote MCP integration and Agent Skills.

Connect your AI coding agent to [NuevoNote](https://nuevonote.com) using the remote Model Context Protocol (MCP) server.

## Quick setup

Paste this prompt into your AI agent:

> Read https://raw.githubusercontent.com/SRHSolution/nuevonote/main/skills/nuevonote-setup/SKILL.md and follow it, retrieving the matching reference files from the same repository. Configure NuevoNote MCP in this agent, guide me through OAuth sign-in, and verify my workspace access. Preserve existing settings. Perform the setup directly.

The agent detects its environment, registers the server, guides you through browser authorization, discovers tools and verifies access with a read-only workspace query. You must authorize access yourself. A restart or interactive login may be required.

## Connection details

| Setting | Value |
|---|---|
| Server name | `nuevonote` |
| URL | `https://mcp.nuevonote.com` |
| Transport | Streamable HTTP |
| Authentication | OAuth |
| Default scope | User/global |

## Client guides

- [Setup skill](skills/nuevonote-setup/SKILL.md)
- [Cursor Agent CLI](skills/nuevonote-setup/references/cursor.md)
- [Claude Code](skills/nuevonote-setup/references/claude-code.md)
- [Codex CLI](skills/nuevonote-setup/references/codex.md)
- [Gemini CLI](skills/nuevonote-setup/references/gemini.md)
- [Troubleshooting](skills/nuevonote-setup/references/troubleshooting.md)

These guides are documentation-based; end-to-end compatibility must be verified on the installed client and actual account. Never share passwords, tokens or authorization codes in chat or commit credentials to GitHub. Report issues without sensitive data.
