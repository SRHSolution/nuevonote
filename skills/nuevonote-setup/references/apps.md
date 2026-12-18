# Claude and ChatGPT apps

Chat apps are configured by the user in the app; an agent cannot add a connector for them. Give the user these steps and the endpoint `https://mcp.nuevonote.com`, then verify in a new chat. The setup page https://nuevonote.com/mcp has the same buttons.

## Claude (web, desktop, mobile)

1. On a computer, open this link. It opens Claude's "Add custom connector" dialog with the name and URL filled in:
   https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NuevoNote&connectorUrl=https%3A%2F%2Fmcp.nuevonote.com
   Manual path: Customize › Connectors › Add › Add custom connector, name `NuevoNote`, URL `https://mcp.nuevonote.com`.
2. Choose Add, then Connect. Sign in to NuevoNote and allow access on the consent screen.
3. On Team and Enterprise plans an owner adds the connector for the organization first; members then choose Connect.
4. A connector added on the web or desktop app also works in the Claude mobile app signed in to the same account.

Verify: in a new chat, turn on NuevoNote from the + menu and ask "Show my NuevoNote workspaces".

Source: https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp

## ChatGPT

1. On a computer, open https://chatgpt.com/plugins and choose Add › Add custom MCP server (workspace admins may see Create MCP plugin).
2. Name `NuevoNote`, Server URL `https://mcp.nuevonote.com`, Authentication OAuth. Leave client ID and secret empty.
3. Create it as a plugin, check that `list_workspaces` is among the discovered tools, install, then sign in to NuevoNote and allow access.
4. Availability depends on the ChatGPT plan and workspace permissions.

Verify: in a new chat, pick NuevoNote with `@` and ask "Show my NuevoNote workspaces".

Source: https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt
