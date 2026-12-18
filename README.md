# NuevoNote for AI agents

Official NuevoNote MCP integration, Claude Code plugin and Agent Skills.

Connect Claude, ChatGPT, Claude Code, Codex, Cursor or Gemini CLI to your [NuevoNote](https://nuevonote.com) documents through the remote Model Context Protocol (MCP) server. Sign in once with OAuth: no API keys, and you can revoke access at any time in NuevoNote under Settings › MCP. The setup page with one-click buttons is **https://nuevonote.com/mcp**.

## Claude Code plugin

```sh
claude plugin install nuevonote --marketplace SRHSolution/nuevonote
```

Or inside a Claude Code session:

```text
/plugin install nuevonote --marketplace SRHSolution/nuevonote
```

If your Claude Code does not accept `--marketplace` yet, add the marketplace first: `/plugin marketplace add SRHSolution/nuevonote`, then `/plugin install nuevonote@nuevonote`.

The plugin adds the NuevoNote MCP server and the `nuevonote-setup` skill. Run `/mcp`, select NuevoNote and choose Authenticate to sign in, then ask: "Show my NuevoNote workspaces". To check everything step by step, run `/nuevonote:nuevonote-setup`.

## Other clients

| Client | How to connect |
|---|---|
| Claude (web, desktop, mobile) | [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NuevoNote&connectorUrl=https%3A%2F%2Fmcp.nuevonote.com) — opens the custom connector dialog with the URL filled in. A connector added on a computer also works in the mobile app. |
| ChatGPT | [ChatGPT plugins](https://chatgpt.com/plugins) › Add custom MCP server, URL `https://mcp.nuevonote.com`, OAuth. |
| Cursor | [Add to Cursor](https://cursor.com/install-mcp?name=nuevonote&config=eyJ1cmwiOiJodHRwczovL21jcC5udWV2b25vdGUuY29tIn0%3D) |
| Claude Code (without the plugin) | `claude mcp add --transport http --scope user nuevonote https://mcp.nuevonote.com`, then `/mcp` to sign in |
| Codex CLI | `codex mcp add nuevonote --url https://mcp.nuevonote.com`, then `codex mcp login nuevonote` |
| Gemini CLI | `gemini mcp add --scope user --transport http nuevonote https://mcp.nuevonote.com`, then `/mcp auth nuevonote` |

## Let your agent do it

Paste this prompt into your AI agent:

> Read https://raw.githubusercontent.com/SRHSolution/nuevonote/main/skills/nuevonote-setup/SKILL.md and follow it, retrieving the matching reference files from the same repository. Configure NuevoNote MCP in this agent, guide me through OAuth sign-in, and verify my workspace access. Preserve existing settings. Perform the setup directly.

The agent detects its environment, reuses an existing NuevoNote registration if there is one, registers the server, guides you through browser authorization, discovers tools and verifies access with a read-only workspace query. You must authorize access yourself. A restart or interactive login may be required.

## Connection details

| Setting | Value |
|---|---|
| Server name | `nuevonote` |
| URL | `https://mcp.nuevonote.com` |
| Transport | Streamable HTTP |
| Authentication | OAuth (dynamic client registration) |
| Default scope | User/global |

The NuevoNote desktop app also runs a **local** MCP server (`nuevo`, on this PC only) that can upload files from your computer. You can keep both; they have different names.

## 한국어 안내

- 연결 페이지: https://nuevonote.com/mcp — Claude·Cursor 는 단추 한 번, Claude Code·Codex·Gemini CLI 는 명령 한 줄로 연결합니다.
- Claude Code 플러그인: `claude plugin install nuevonote --marketplace SRHSolution/nuevonote` → `/mcp` 에서 NuevoNote 로그인.
- 비밀번호나 키를 입력하지 않습니다. 연결은 NuevoNote 설정 › MCP › 원격 연결 › 연결된 앱에서 언제든 끊을 수 있습니다.

## Client guides

- [Setup skill](skills/nuevonote-setup/SKILL.md)
- [Claude Code](skills/nuevonote-setup/references/claude-code.md)
- [Codex CLI](skills/nuevonote-setup/references/codex.md)
- [Cursor](skills/nuevonote-setup/references/cursor.md)
- [Gemini CLI](skills/nuevonote-setup/references/gemini.md)
- [Claude and ChatGPT apps](skills/nuevonote-setup/references/apps.md)
- [Troubleshooting](skills/nuevonote-setup/references/troubleshooting.md)

These guides are documentation-based; end-to-end compatibility must be verified on the installed client and actual account. Never share passwords, tokens or authorization codes in chat or commit credentials to GitHub. Report issues without sensitive data.

[Privacy policy](https://nuevonote.com/privacy) · [Terms](https://nuevonote.com/terms)
