# Errors and retries

Every error has a stable code and a message that says what to do next. MCP returns it in `structuredContent.error`, REST as RFC 9457 problem details with `code`. The CLI exits 1 and prints the error with its `code`: on stdout as JSON with `--json`, otherwise on stderr. A usage error, such as a missing key, flag or `--yes`, exits 2 with a message and no code.

| Code | HTTP | What to do |
| --- | --- | --- |
| `not_found` | 404 | The message names the list call that shows valid ids. Call it. |
| `invalid_input` | 422 | Fix the field named in the message; `issues` lists every problem. A field the capability does not have is refused, and the message lists the fields it has. |
| `conflict` | 409 | The thing already exists, or is not ready yet. For `domain_verify`, DNS does not show the record yet: wait and call it again. Otherwise follow the message. |
| `consent_required` | 403 | The domain must be verified first. Follow "Verify a domain" in SKILL.md. |
| `plan_limit` | 403 | The plan of the workspace has no room for this. The message names the limit and its size; `plan_get` shows what is used. Do not retry, unless the message says when the next one can run: then wait until that time. Tell the user what they can pause or remove, or that a larger plan allows it. |
| `confirmation_required` | 428 | The action needs the user to confirm. If they have not been asked, ask, and repeat the call with confirmation only if they agree. If they declined, stop. |
| `forbidden` | 401, 403 | HTTP 401: the key or sign-in is missing, invalid or expired; check the header, or sign in again. Otherwise the key, sign-in or role lacks a scope, or the connection is read-only; `whoami_get` shows which. |
| `idempotency_mismatch` | 422 | A retry changed its input. Use a new idempotency key for a new request. |
| `not_implemented` | 501 | The server does not support this yet. Tell the user; do not retry. |
| `internal` | 500 | The server failed. Retry once with the same idempotency key, then report the failure. |

## Retries

Writes that are not idempotent (`monitor_add`, `monitor_remove`, `heartbeat_add`, `heartbeat_rotate`, `heartbeat_remove`, `incident_note`, `exception_add`, `exception_remove`, `apikey_create`, `apikey_revoke`, `member_invite`, `member_remove`, `invite_revoke`, `connection_end`) use an idempotency key. REST requires the `Idempotency-Key` header and returns `invalid_input` without it. MCP takes the optional `_meta` key `io.scoltra/idempotencyKey`, and A2A uses the message id. A retry with the same key within 24 hours returns the first response instead of acting twice. After that it counts as a new request. Every other capability is safe to repeat.
