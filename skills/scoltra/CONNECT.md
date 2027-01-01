# Connect to Scoltra

MCP clients sign in with OAuth: add the server, then sign in on the page the client opens. Clients that cannot sign in, and the CLI, REST and A2A, send an API key as `Authorization: Bearer <key>`. REST and A2A also accept the access token an MCP client holds; for scripts, use a key. Sign-up is open, with a limit on new workspaces each day. A person with no account creates a workspace at https://cp.scoltra.com/auth/sign-in?new=1; send them there, not to `https://cp.scoltra.com`.

A key belongs to one workspace and carries scopes. An owner or admin makes keys on the Authority page, `https://cp.scoltra.com/authority`, after signing in, or with `apikey_create`, and revokes them there or with `apikey_revoke`. Keep the key in an environment variable such as `SCOLTRA_TOKEN`. Never print it, paste it into chat, or commit it.

An MCP client that signs in is a connection: it acts as the person who signed in, and it can never do more than that person can. The Authority page lists the connected agents. A person can disconnect the agents they connected there, and an owner or admin can disconnect any of them. An agent lists the connections with `connection_list`. With `connection_end` it can end its own connection, unless it is read-only; to end another, it needs the `members:write` scope. The answer has `reconnect`: tell the user what `how` says.

MCP is at `https://mcp.scoltra.com/mcp`. For a client that should only read, it is at `https://mcp.scoltra.com/mcp/read-only`. REST, A2A and the CLI use `https://cp.scoltra.com`.

## Check the connection

Call `whoami_get` on whichever surface you use. It returns the workspace and the scopes of the sign-in or the key. A `401` means the key or the sign-in is missing, wrong or expired; signing in again can help. A missing scope is a `forbidden` error: HTTP 403 on REST, and for a sign-in on every surface. A 403 at sign-in can also mean that sign-up was refused, that today is full, or that the workspace is closed. If today is full, the person is on the waiting list and gets an email when there is a place; tell them so.

## MCP

- Endpoint: `https://mcp.scoltra.com/mcp`, Streamable HTTP, protocol 2026-07-28. 2025-era clients also work, but they cannot run destructive tools (see "Stop watching a site" in [SKILL.md](SKILL.md)).
- Sign in with OAuth. The server answers a request without a credential with `401` and a `WWW-Authenticate` header that names its OAuth metadata, so the client finds the sign-in page by itself. Use `https://mcp.scoltra.com/mcp` for this; the client cannot start a sign-in at `https://cp.scoltra.com/mcp`.
- Read-only endpoint: `https://mcp.scoltra.com/mcp/read-only`, set up the same way. It lists only the tools that read, and every other call is `forbidden`. A refused change is recorded in the audit log. The sign-in page may still list permissions to change things; the server refuses them all the same. A connection made there stays read-only: `read_only` is true in `whoami_get` and `connection_list`. If the user wants you to make changes, ask them to disconnect it on the Authority page and connect again at `https://mcp.scoltra.com/mcp`. A client can be connected at both addresses. They are two connections, and ending one keeps the other. If a new sign-in after an end is refused with `401`, ask the user to wait a minute and connect again. An API key only reads there too.
- Add the server in the user's client. Each line uses `https://mcp.scoltra.com/mcp`; use `https://mcp.scoltra.com/mcp/read-only` in its place for read only. Claude Code has been tested, Claude on the web at the read-only address, and Codex at the full address; for the others, these steps come from the client's own docs.
  - Claude Code: `claude mcp add --transport http scoltra https://mcp.scoltra.com/mcp`, then `/mcp`, pick `scoltra`, and sign in in the browser.
  - Claude on the web and in the desktop app: claude.ai, Customize > Connectors > + Add > Add custom connector, with the URL and the sign-in method OAuth, then Connect. On a Team or Enterprise plan an owner adds it in Organization settings > Connectors. Not in `claude_desktop_config.json`, which is for local servers.
  - ChatGPT, on the web: Plugins > + > Add custom MCP server, with the URL under Connection and OAuth, then Create as a plugin, and install it. Not every plan can; on Business only an admin or owner can. OpenAI documents only a sign-in here, not an API key.
  - Codex (CLI, IDE extension and ChatGPT desktop app share it): `codex mcp add scoltra --url https://mcp.scoltra.com/mcp`, which starts the sign-in itself. Run `codex mcp login scoltra` only if no sign-in starts or it has to be done again.
  - Cursor: in `~/.cursor/mcp.json`, `{"mcpServers": {"scoltra": {"url": "https://mcp.scoltra.com/mcp"}}}`, then sign in when Cursor asks.
  - VS Code with GitHub Copilot: MCP: Add Server > HTTP, or in `~/.copilot/mcp-config.json`, `{"mcpServers": {"scoltra": {"type": "http", "url": "https://mcp.scoltra.com/mcp", "tools": ["*"]}}}`. Copilot Business and Enterprise need the MCP servers in Copilot policy on.
  - Gemini CLI: `gemini mcp add --transport http --scope user scoltra https://mcp.scoltra.com/mcp`; it signs in on first use, or with `/mcp auth scoltra`. The sign-in needs a local browser.

  A person in two or more workspaces picks one at sign-in; the client stays with it until it signs in again. Other clients that support OAuth for remote MCP servers should work the same way: add a remote server with the endpoint URL and sign in when the client asks.
- With an API key instead, for a client that cannot sign in: send the header `Authorization: Bearer <key>`. Never write the key into a file that is committed, such as a project's `.mcp.json`, `.cursor/mcp.json` or `.gemini/settings.json`.
  - Claude Code: `claude mcp add --transport http scoltra https://mcp.scoltra.com/mcp --header "Authorization: Bearer $SCOLTRA_TOKEN"`, in the default local scope, never `--scope project`. A shared `.mcp.json` can say `"Authorization": "Bearer ${SCOLTRA_TOKEN}"`, and Claude Code expands it from each user's environment.
  - Claude on the web: sign-in method API key, sent as Authorization: Bearer. On Team and Enterprise that one key is shared by everyone in the organization.
  - Codex: `codex mcp add scoltra --url https://mcp.scoltra.com/mcp --bearer-token-env-var SCOLTRA_TOKEN`.
  - Cursor: `"headers": {"Authorization": "Bearer ${env:SCOLTRA_TOKEN}"}`.
  - VS Code: `"headers": {"Authorization": "Bearer ${SCOLTRA_TOKEN}"}`, with the braces.
  - Gemini CLI: `gemini mcp add --transport http --scope user --header "Authorization: Bearer $SCOLTRA_TOKEN" scoltra https://mcp.scoltra.com/mcp`; the shell expands the key into `~/.gemini/settings.json`.

Clients that support the MCP Skills extension receive this skill from the server. The server marks it cacheable for an hour, so a copy can lag a server upgrade by that long.

## CLI

The CLI is `scoltra`, a package on npm for Node.js 22.12 or newer: `npm install -g scoltra`. Ask the user before you install it; without it, use MCP or REST.

- Base URL: `https://cp.scoltra.com`, unless `--url` or `SCOLTRA_URL` names another. Key: `--token` or `SCOLTRA_TOKEN`.
- Add `--json` for machine output. Most lists, such as `monitor list`, print one JSON object per line. `check list` and the reports print a single object with the list inside it.
- Destructive commands need `--yes`, after the user agrees.
- Exit codes: 0 clear, 10 warning, 11 down, 12 incomplete, 13 paused, 1 tool error, 2 usage error. Only reads exit with a state: a single object exits with its own state, a paused monitor exits paused, and a list of results exits with the worst state among the rows returned, so a history of `result_list` exits `down` if any returned result was down. An object without a state, such as an active monitor, exits 0. A write that succeeds always exits 0.
- If a list has a next page, stderr gets one line, `{"next_cursor": "..."}`; pass it back with `--after` (or `--before` for `result_list`, which lists newest first). Add `--all` to fetch every page in one command.

## REST

- Base URL: `https://cp.scoltra.com`. Every path starts with `/v1`.
- The OpenAPI description is at `https://cp.scoltra.com/v1/openapi.json`.
- Writes that are not idempotent need an `Idempotency-Key` header with a fresh UUID; without it the server returns `invalid_input`. Reuse the same key only to retry the same request, within 24 hours: after that, it counts as a new request.
- Examples:

  ```bash
  curl -s -H "Authorization: Bearer $SCOLTRA_TOKEN" https://cp.scoltra.com/v1/monitors
  curl -s -X POST -H "Authorization: Bearer $SCOLTRA_TOKEN" -H "Idempotency-Key: $(uuidgen)" \
    -H "Content-Type: application/json" -d '{"url": "https://example.com"}' https://cp.scoltra.com/v1/monitors
  ```

- Errors use RFC 9457 problem details with a stable `code`; see [ERRORS.md](ERRORS.md).

## A2A

- Agent card: `https://cp.scoltra.com/.well-known/agent-card.json`.
- Send a DataPart `{"capability": "<noun>_<verb>", "input": {...}}` to the skill `scoltra.<noun>.<verb>`. The card's capability-envelope extension carries the input schema for each skill.
