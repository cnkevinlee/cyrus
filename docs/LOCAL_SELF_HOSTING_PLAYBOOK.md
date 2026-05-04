# Local Self-Hosting Playbook

This note captures the local Cyrus setup pattern used for a self-hosted macOS
runtime. It is intentionally sanitized: do not commit `~/.cyrus/.env`,
`~/.cyrus/config.json`, OAuth tokens, webhook secrets, or tunnel credentials.

## Runtime Layout

- Cyrus home: `~/.cyrus`
- Repository cache: `~/.cyrus/repos`
- Issue worktrees: `~/.cyrus/worktrees`
- Runtime logs: `~/.cyrus/logs`
- Public webhook URL: `https://<host>/linear-webhook`
- Status endpoint: `https://<host>/status`

Run Cyrus as a user LaunchAgent so it survives terminal restarts:

```xml
<key>ProgramArguments</key>
<array>
  <string>/Users/<user>/.local/bin/cyrus</string>
  <string>start</string>
</array>
```

Run the public ingress separately, for example with Cloudflare Tunnel:

```yaml
tunnel: <tunnel-id>
credentials-file: /Users/<user>/.cloudflared/<tunnel-id>.json

ingress:
  - hostname: <host>
    service: http://localhost:3456
  - service: http_status:404
```

## Linear App

Use one Linear OAuth app for the self-hosted Cyrus runtime:

- Redirect URL: `https://<host>/callback`
- Webhook URL: `https://<host>/linear-webhook`
- Required event family: Agent session events
- Recommended event families: inbox notifications and permission changes

The webhook signing secret belongs only in `~/.cyrus/.env`.

## Repository Routing

Use Linear Project membership to route issues to repositories. Each configured
repository should have `projectKeys` matching the exact Linear Project names:

```json
{
  "name": "example-service",
  "repositoryPath": "/Users/<user>/.cyrus/repos/example-service",
  "baseBranch": "main",
  "githubUrl": "git@github.com:org/example-service",
  "linearWorkspaceId": "<workspace-id>",
  "workspaceBaseDir": "/Users/<user>/.cyrus/worktrees",
  "isActive": true,
  "projectKeys": ["Example Service"]
}
```

Do not use broad `teamKeys` when many repositories share the same Linear team;
otherwise issues without a Project can route to the wrong repository.

## Runner Routing

Keep the default runner conservative:

```json
{
  "defaultRunner": "claude",
  "claudeDefaultModel": "opus",
  "claudeDefaultFallbackModel": "sonnet",
  "codexDefaultModel": "gpt-5.3-codex"
}
```

Use Linear labels to select the agent:

- `Codex_todo` routes the session to the Codex runner.
- `CC_todo` routes the session to the Claude Code runner.

The runner selector is case-insensitive and also accepts these aliases:

- Codex: `codex`, `openai`, `codex_todo`, `codex-todo`
- Claude Code: `claude`, `cc_todo`, `cc-todo`, `claude_code`, `claude-code`

For one-off overrides, the issue description tags still work:

```text
[agent=codex]
[model=gpt-5.3-codex]
```

Description tags take priority over labels.

## Smoke Tests

Minimal read-only test:

1. Create a Linear issue in a Project that maps to a configured repository.
2. Add `Codex_todo` or `CC_todo`.
3. Start an agent session with Cyrus.
4. Watch logs:

```bash
tail -f ~/.cyrus/logs/cyrus.out.log
```

Expected signals:

- `webhook_received` with `AgentSessionEvent`
- `Repository selected: <repo> (project-based routing)`
- `CodexRunner` for `Codex_todo`, or `claude_query_options` for `CC_todo`
- worktree under `~/.cyrus/worktrees/<ISSUE-ID>`
- final result comment in Linear

PR-path smoke test:

1. Use a low-risk repository.
2. Ask Cyrus to create or update a harmless marker file.
3. Confirm a branch is pushed and a GitHub PR is opened.

## Security Notes

- Keep `~/.cyrus/.env` and `~/.cyrus/config.json` mode `0600`.
- Do not store Linear, Claude, OpenAI, webhook, GitHub, or Cloudflare secrets in
  git.
- If a token appears in chat, shell history, or process arguments, rotate it.
- Prefer SSH or existing `gh` authentication for repository operations; do not
  put GitHub tokens in repository hook commands.
