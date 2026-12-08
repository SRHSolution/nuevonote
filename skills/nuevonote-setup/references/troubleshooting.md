# Troubleshooting

- Not listed: inspect actual OS user, home directory, config scope, syntax, and project overrides; validate the config and restart the target agent.
- 401 / needsAuth: use the native login flow for this exact server. A 401 before OAuth is not proof the server is down.
- Redirect mismatch, DCR or OAuth metadata error: report redacted error, agent version and stage; check current client documentation. Do not fabricate OAuth metadata or use arbitrary client secrets. Escalate a compatibility issue if unresolved.
- 403: inspect account consent, workspace access and managed policy. Do not bypass access controls.
- TLS/DNS/timeout/5xx: check network reachability, HTTPS certificate and exact endpoint. Do not disable TLS validation. Retry transient failures with restraint.
- Authenticated but no tools: check enabled state, refresh discovery or restart session, and check supported MCP protocol negotiation. Report the error if tools remain absent.
- Unexpected workspaces: ask the user to confirm their account; use the native logout/re-authentication flow only with permission. Do not revoke other connections.
- Headless/Orca: confirm that the browser callback is reachable from the environment and that the session uses the expected OS user and home. Use only supported manual OAuth flows.
- Redact tokens, cookies, authorization codes, callback URLs containing codes, private paths and workspace contents in diagnostics. Never upload local configuration or credentials to GitHub.
