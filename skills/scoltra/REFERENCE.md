# Scoltra reference

Generated from the capability contracts. Each capability has the same name and JSON on MCP, A2A, the CLI and REST. A field a capability does not have is refused. On MCP a destructive tool asks the user its own question, and a `confirm` field does not skip it.

## Contents

- monitor: `monitor_add`, `monitor_list`, `monitor_get`, `monitor_update`, `monitor_pause`, `monitor_resume`, `monitor_remove`
- heartbeat: `heartbeat_add`, `heartbeat_list`, `heartbeat_get`, `heartbeat_update`, `heartbeat_pause`, `heartbeat_resume`, `heartbeat_rotate`, `heartbeat_remove`
- check: `check_list`, `check_configure`, `check_run`
- result: `result_list`, `result_get`
- summary: `summary_list`
- incident: `incident_list`, `incident_get`, `incident_ack`, `incident_note`, `incident_window`, `incident_results`
- report: `report_links`, `report_sitemap`, `report_perf`, `report_readiness`
- exception: `exception_add`, `exception_list`, `exception_remove`
- domain: `domain_list`, `domain_claim`, `domain_verify`
- apikey: `apikey_list`, `apikey_create`, `apikey_revoke`
- member: `member_list`, `member_invite`, `member_role`, `member_alerts`, `member_remove`
- invite: `invite_list`, `invite_revoke`
- connection: `connection_list`, `connection_end`
- audit: `audit_list`
- workspace: `workspace_export`
- watch: `watch_get`
- plan: `plan_get`
- whoami: `whoami_get`
- capability: `capability_list`

## monitor

### `monitor_add`

Add a website or endpoint to watch and return the new monitor with its default checks (uptime, tls, domain, dns enabled; crawl, sitemap, perf disabled until the domain is verified). Use when the user asks to start monitoring a site.

- Effect: write, not idempotent (send an idempotency key). Scope: `monitors:write`.
- MCP `monitor_add` · A2A `scoltra.monitor.add` · REST `POST /v1/monitors`
- CLI `scoltra monitor add <url> [--name <name>]`
- Returns `id`, `workspaceId`, `slug`, `url`, `name`, `paused`, `pausedByPlan`, `locations`, `runsFrom`, `createdAt`, `checks`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `url` | string | yes | URL or host to watch, e.g. https://staging.example.com |
| `name` | string | no | Display name; defaults to the host |

Example (Watch a staging site): `{"url":"https://staging.example.com"}`

### `monitor_list`

List the monitors in this workspace with their slug, URL and paused flag. Use first when you need a valid monitor slug.

- Effect: read, idempotent. Scope: `monitors:read`.
- MCP `monitor_list` · A2A `scoltra.monitor.list` · REST `GET /v1/monitors`
- CLI `scoltra monitor list [--limit <limit>] [--after <after>] [--all]`
- Returns `monitors`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `50`. |
| `after` | string | no | next_cursor from the previous page |

Example (Every monitor): `{}`

### `monitor_get`

Return one monitor and the configuration of each of its checks. Use to see what is watched for a site.

- Effect: read, idempotent. Scope: `monitors:read`.
- MCP `monitor_get` · A2A `scoltra.monitor.get` · REST `GET /v1/monitors/{monitor}`
- CLI `scoltra monitor get <monitor>`
- Returns `id`, `workspaceId`, `slug`, `url`, `name`, `paused`, `pausedByPlan`, `locations`, `runsFrom`, `createdAt`, `checks`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |

Example (One monitor): `{"monitor":"staging-example-com"}`

### `monitor_update`

Change a monitor display name, or the locations its availability checks run from, and return the full monitor. Locations are network labels; an empty list lets the server pick, spread over areas. A plan allows a number of locations; a failure is still confirmed from every location. Use when the user wants a clearer name or checks from particular places.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `monitor_update` · A2A `scoltra.monitor.update` · REST `PATCH /v1/monitors/{monitor}`
- CLI `scoltra monitor update <monitor> [--name <name>] [--locations <locations>]`
- Returns `id`, `workspaceId`, `slug`, `url`, `name`, `paused`, `pausedByPlan`, `locations`, `runsFrom`, `createdAt`, `checks`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `name` | string | no |  |
| `locations` | array | no |  |

Example (Rename): `{"monitor":"staging-example-com","name":"Shop staging"}`

### `monitor_pause`

Pause every check for one monitor and return the monitor. Paused monitors report the state paused and open no incidents. Use during planned maintenance.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `monitor_pause` · A2A `scoltra.monitor.pause` · REST `POST /v1/monitors/{monitor}/pause`
- CLI `scoltra monitor pause <monitor>`
- Returns `id`, `workspaceId`, `slug`, `url`, `name`, `paused`, `pausedByPlan`, `locations`, `runsFrom`, `createdAt`, `checks`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |

Example (Maintenance window): `{"monitor":"staging-example-com"}`

### `monitor_resume`

Resume checks for a paused monitor and return the monitor. Use when maintenance is over.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `monitor_resume` · A2A `scoltra.monitor.resume` · REST `POST /v1/monitors/{monitor}/resume`
- CLI `scoltra monitor resume <monitor>`
- Returns `id`, `workspaceId`, `slug`, `url`, `name`, `paused`, `pausedByPlan`, `locations`, `runsFrom`, `createdAt`, `checks`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |

Example (After maintenance): `{"monitor":"staging-example-com"}`

### `monitor_remove`

Remove a monitor and its check configuration, and return what was removed. This cannot be undone. Use only when the user explicitly asks to stop watching a site; prefer monitor_pause otherwise.

- Effect: destructive, not idempotent (send an idempotency key). Scope: `monitors:write`.
- MCP `monitor_remove` · A2A `scoltra.monitor.remove` · REST `DELETE /v1/monitors/{monitor}`
- CLI `scoltra monitor remove <monitor> --yes`
- Returns `removed`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `confirm` | boolean | no | Set to true only after the user has confirmed this destructive action. |

Example (After the user confirmed): `{"monitor":"staging-example-com","confirm":true}`

## heartbeat

### `heartbeat_add`

Add a heartbeat for a scheduled job (cron job, backup, worker) and return it with its secret ping_url, which is shown once. The job calls ping_url when it succeeds, ping_url/start when it starts, ping_url/fail when it fails, or ping_url/ followed by its exit code, from 0 to 255, where 0 is a success. An incident opens when a success is late, when the job reports a failure, or when a run takes too long. Use when the user wants to know that a job still runs. Job output is never stored.

- Effect: write, not idempotent (send an idempotency key). Scope: `monitors:write`.
- MCP `heartbeat_add` · A2A `scoltra.heartbeat.add` · REST `POST /v1/heartbeats`
- CLI `scoltra heartbeat add <name> [--interval-seconds <interval_seconds>] [--cron <cron>] [--timezone <timezone>] [--grace-seconds <grace_seconds>] [--max-run-seconds <max_run_seconds>] [--[no-]badge]`
- Returns `id`, `slug`, `name`, `state`, `fault`, `summary`, `interval_seconds`, `cron`, `timezone`, `grace_seconds`, `max_run_seconds`, `expected_at`, `running_since`, `last_success_at`, `last_failure_at`, `last_exit_code`, `last_run_ms`, `badge_url`, `created_at`, `ping_url`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `name` | string | yes | What the job is, e.g. Nightly backup |
| `interval_seconds` | integer | no | Expect a success this often, counted from the last one. Give this or cron |
| `cron` | string | no | Expect a success at these times: five fields, e.g. `0 2 * * *` |
| `timezone` | string | no | Time zone of the cron expression, e.g. Europe/Amsterdam; UTC by default |
| `grace_seconds` | integer | no | How much later is still in time; 300 by default. Allow for how long the job takes |
| `max_run_seconds` | integer | no | How long a run may take after a start signal; the grace period by default |
| `badge` | boolean | no | Make a public status image. Anyone with its address sees the name and the state |

Example (A backup at 2 at night that may take half an hour): `{"name":"Nightly backup","cron":"0 2 * * *","timezone":"Europe/Amsterdam","grace_seconds":1800}`

### `heartbeat_list`

List the heartbeats in this workspace with their state, schedule and last success. Use first when you need a valid heartbeat slug, or to see which jobs are late or failed.

- Effect: read, idempotent. Scope: `monitors:read`.
- MCP `heartbeat_list` · A2A `scoltra.heartbeat.list` · REST `GET /v1/heartbeats`
- CLI `scoltra heartbeat list [--limit <limit>] [--after <after>] [--all]`
- Returns `heartbeats`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `50`. |
| `after` | string | no | next_cursor from the previous page |

Example (Every heartbeat): `{}`

### `heartbeat_get`

Return one heartbeat: its state, why it is down, when the next success is expected, and its last success, failure, exit code and run time. It never returns the secret address. Use to see whether a job ran.

- Effect: read, idempotent. Scope: `monitors:read`.
- MCP `heartbeat_get` · A2A `scoltra.heartbeat.get` · REST `GET /v1/heartbeats/{heartbeat}`
- CLI `scoltra heartbeat get <heartbeat>`
- Returns `id`, `slug`, `name`, `state`, `fault`, `summary`, `interval_seconds`, `cron`, `timezone`, `grace_seconds`, `max_run_seconds`, `expected_at`, `running_since`, `last_success_at`, `last_failure_at`, `last_exit_code`, `last_run_ms`, `badge_url`, `created_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `heartbeat` | string | yes | Heartbeat slug (e.g. nightly-backup) or id (hbt_...) |

Example (Did the backup run?): `{"heartbeat":"nightly-backup"}`

### `heartbeat_update`

Change the name, schedule, grace period, longest run or badge of a heartbeat and return it. A new schedule counts from now on. The slug and the secret address stay the same. Use when a job moves to other times or takes longer than expected.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `heartbeat_update` · A2A `scoltra.heartbeat.update` · REST `PATCH /v1/heartbeats/{heartbeat}`
- CLI `scoltra heartbeat update <heartbeat> [--name <name>] [--interval-seconds <interval_seconds>] [--cron <cron>] [--timezone <timezone>] [--grace-seconds <grace_seconds>] [--max-run-seconds <max_run_seconds>] [--[no-]badge]`
- Returns `id`, `slug`, `name`, `state`, `fault`, `summary`, `interval_seconds`, `cron`, `timezone`, `grace_seconds`, `max_run_seconds`, `expected_at`, `running_since`, `last_success_at`, `last_failure_at`, `last_exit_code`, `last_run_ms`, `badge_url`, `created_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `heartbeat` | string | yes | Heartbeat slug (e.g. nightly-backup) or id (hbt_...) |
| `name` | string | no |  |
| `interval_seconds` | integer | no | Expect a success this often, counted from the last one. Give this or cron |
| `cron` | string | no | Expect a success at these times: five fields, e.g. `0 2 * * *` |
| `timezone` | string | no | Time zone of the cron expression, e.g. Europe/Amsterdam; UTC by default |
| `grace_seconds` | integer | no | How much later is still in time; 300 by default. Allow for how long the job takes |
| `max_run_seconds` | integer | no | How long a run may take after a start signal; the grace period by default |
| `badge` | boolean | no | Make a public status image. Anyone with its address sees the name and the state |

Example (Allow runs of two hours): `{"heartbeat":"nightly-backup","max_run_seconds":7200}`

### `heartbeat_pause`

Pause a heartbeat and return it. Its address still answers, but signals change nothing and no incident opens; an open one is closed. Use when a job is off on purpose.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `heartbeat_pause` · A2A `scoltra.heartbeat.pause` · REST `POST /v1/heartbeats/{heartbeat}/pause`
- CLI `scoltra heartbeat pause <heartbeat>`
- Returns `id`, `slug`, `name`, `state`, `fault`, `summary`, `interval_seconds`, `cron`, `timezone`, `grace_seconds`, `max_run_seconds`, `expected_at`, `running_since`, `last_success_at`, `last_failure_at`, `last_exit_code`, `last_run_ms`, `badge_url`, `created_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `heartbeat` | string | yes | Heartbeat slug (e.g. nightly-backup) or id (hbt_...) |

Example (The job is off for a while): `{"heartbeat":"nightly-backup"}`

### `heartbeat_resume`

Resume a paused heartbeat and return it. It is incomplete until the next signal, and expected from now on. Use when the job runs again.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `heartbeat_resume` · A2A `scoltra.heartbeat.resume` · REST `POST /v1/heartbeats/{heartbeat}/resume`
- CLI `scoltra heartbeat resume <heartbeat>`
- Returns `id`, `slug`, `name`, `state`, `fault`, `summary`, `interval_seconds`, `cron`, `timezone`, `grace_seconds`, `max_run_seconds`, `expected_at`, `running_since`, `last_success_at`, `last_failure_at`, `last_exit_code`, `last_run_ms`, `badge_url`, `created_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `heartbeat` | string | yes | Heartbeat slug (e.g. nightly-backup) or id (hbt_...) |

Example (The job is on again): `{"heartbeat":"nightly-backup"}`

### `heartbeat_rotate`

Make a new secret ping_url for a heartbeat and return it once. The old address stops working at once, so the job must get the new one. Use when the address was lost or leaked.

- Effect: write, not idempotent (send an idempotency key). Scope: `monitors:write`.
- MCP `heartbeat_rotate` · A2A `scoltra.heartbeat.rotate` · REST `POST /v1/heartbeats/{heartbeat}/rotate`
- CLI `scoltra heartbeat rotate <heartbeat>`
- Returns `id`, `slug`, `name`, `state`, `fault`, `summary`, `interval_seconds`, `cron`, `timezone`, `grace_seconds`, `max_run_seconds`, `expected_at`, `running_since`, `last_success_at`, `last_failure_at`, `last_exit_code`, `last_run_ms`, `badge_url`, `created_at`, `ping_url`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `heartbeat` | string | yes | Heartbeat slug (e.g. nightly-backup) or id (hbt_...) |

Example (The address was lost): `{"heartbeat":"nightly-backup"}`

### `heartbeat_remove`

Remove a heartbeat and return what was removed. Its address stops working. This cannot be undone. Use only when the user explicitly asks to stop watching a job; prefer heartbeat_pause otherwise.

- Effect: destructive, not idempotent (send an idempotency key). Scope: `monitors:write`.
- MCP `heartbeat_remove` · A2A `scoltra.heartbeat.remove` · REST `DELETE /v1/heartbeats/{heartbeat}`
- CLI `scoltra heartbeat remove <heartbeat> --yes`
- Returns `removed`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `heartbeat` | string | yes | Heartbeat slug (e.g. nightly-backup) or id (hbt_...) |
| `confirm` | boolean | no | Set to true only after the user has confirmed this destructive action. |

Example (After the user confirmed): `{"heartbeat":"nightly-backup","confirm":true}`

## check

### `check_list`

Return each check configured for one monitor with its enabled flag and interval. Use to see what is tested.

- Effect: read, idempotent. Scope: `monitors:read`.
- MCP `check_list` · A2A `scoltra.check.list` · REST `GET /v1/monitors/{monitor}/checks`
- CLI `scoltra check list <monitor>`
- Returns `monitor`, `checks`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |

Example (Checks for staging): `{"monitor":"staging-example-com"}`

### `check_configure`

Enable, disable or change the interval of one check on a monitor and return the check. Crawl, sitemap and perf need a verified domain. readiness runs with the crawl: it needs the crawl check on, without a login, and has no interval of its own. Use when the user wants a check on, off or more frequent.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `check_configure` · A2A `scoltra.check.configure` · REST `PATCH /v1/monitors/{monitor}/checks/{check}`
- CLI `scoltra check configure <monitor> <check> [--[no-]enabled] [--interval-seconds <interval_seconds>]`
- Returns `monitor`, `check`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `check` | `uptime` \| `tls` \| `domain` \| `dns` \| `crawl` \| `sitemap` \| `perf` \| `readiness` | yes | Kind of check. readiness works only on a server that offers it |
| `enabled` | boolean | no |  |
| `interval_seconds` | integer | no |  |

Example (Every minute): `{"monitor":"staging-example-com","check":"uptime","interval_seconds":60}`

### `check_run`

Make one check of a monitor due now and return when it was asked for. The result arrives when a location has run it: read it with result_list. The check has to be enabled and the monitor not paused. To protect the site, a check runs on request at most once in 60 seconds after its last result for uptime, tls and dns, and once in 15 minutes for domain, crawl, sitemap and perf; sooner, the answer is a conflict that says when it can run again. Asking for readiness runs the crawl, with the same limits. The plan can limit how many checks run on request in 24 hours: plan_get shows how many are left, and plan_limit says when the next one can run. Use during an incident to learn whether a fix worked.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `check_run` · A2A `scoltra.check.run` · REST `POST /v1/monitors/{monitor}/checks/{check}/run`
- CLI `scoltra check run <monitor> <check>`
- Returns `monitor`, `check`, `requested_at`, `last_checked_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `check` | `uptime` \| `tls` \| `domain` \| `dns` \| `crawl` \| `sitemap` \| `perf` \| `readiness` | yes | Kind of check. readiness works only on a server that offers it |

Example (Did the fix work?): `{"monitor":"staging-example-com","check":"uptime"}`

## result

### `result_list`

Return recent check results, newest first, each with its state, one-line summary and evidence. Use to answer whether a site was healthy recently.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `result_list` · A2A `scoltra.result.list` · REST `GET /v1/results`
- CLI `scoltra result list [--monitor <monitor>] [--check <uptime|tls|domain|dns|crawl|sitemap|perf|readiness>] [--limit <limit>] [--before <before>] [--all]`
- Returns `results`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | no | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `check` | `uptime` \| `tls` \| `domain` \| `dns` \| `crawl` \| `sitemap` \| `perf` \| `readiness` | no | Kind of check. readiness works only on a server that offers it |
| `limit` | integer | no |  Default `50`. |
| `before` | string | no | next_cursor from the previous page |

Example (Recent uptime results): `{"monitor":"staging-example-com","check":"uptime"}`

### `result_get`

Return one check result with its state and all evidence per probe or URL. Use to explain a failure.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `result_get` · A2A `scoltra.result.get` · REST `GET /v1/results/{result}`
- CLI `scoltra result get <result>`
- Returns `id`, `monitor`, `check`, `state`, `incomplete_reason`, `summary`, `evidence`, `checked_at`, `next_check_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `result` | string | yes | Result id (res_...) |

Example (One result): `{"result":"res_01JF2Q8M4T"}`

## summary

### `summary_list`

Return one summary per monitor, check and hour, with how many results had each state and the lowest, average and highest latency. Use for uptime over weeks or months, also for the time before the oldest full result.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `summary_list` · A2A `scoltra.summary.list` · REST `GET /v1/summaries`
- CLI `scoltra summary list [--monitor <monitor>] [--check <uptime|tls|domain|dns|crawl|sitemap|perf|readiness>] [--limit <limit>] [--before <before>] [--all]`
- Returns `summaries`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | no | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `check` | `uptime` \| `tls` \| `domain` \| `dns` \| `crawl` \| `sitemap` \| `perf` \| `readiness` | no | Kind of check. readiness works only on a server that offers it |
| `limit` | integer | no |  Default `48`. |
| `before` | string | no | next_cursor from the previous page |

Example (The last day of uptime): `{"monitor":"staging-example-com","check":"uptime","limit":24}`

## incident

### `incident_list`

Return incidents, open first, with their state, subject and when they opened. Use to answer "is anything down" or before triage.

- Effect: read, idempotent. Scope: `incidents:read`.
- MCP `incident_list` · A2A `scoltra.incident.list` · REST `GET /v1/incidents`
- CLI `scoltra incident list [--status <open|resolved|all>] [--limit <limit>]`
- Returns `incidents`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `status` | `open` \| `resolved` \| `all` | no |  Default `"open"`. |
| `limit` | integer | no |  Default `50`. |

Example (Everything currently down or warning): `{"status":"open"}`

### `incident_get`

Return one incident with its acknowledgement and notes. Use when triaging a specific incident.

- Effect: read, idempotent. Scope: `incidents:read`.
- MCP `incident_get` · A2A `scoltra.incident.get` · REST `GET /v1/incidents/{incident}`
- CLI `scoltra incident get <incident>`
- Returns `id`, `workspaceId`, `subject`, `monitor`, `check`, `state`, `status`, `summary`, `latest`, `opened_at`, `started_at`, `worsened_at`, `resolved_at`, `acknowledged_by`, `acknowledged_at`, `notes`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `incident` | string | yes | Incident id (inc_...) |

Example (One incident): `{"incident":"inc_01JF2Q8M4T"}`

### `incident_ack`

Acknowledge an incident so others know someone is on it, and return the incident. Repeating it changes nothing. Use when the user takes ownership.

- Effect: write, idempotent. Scope: `incidents:write`.
- MCP `incident_ack` · A2A `scoltra.incident.ack` · REST `POST /v1/incidents/{incident}/ack`
- CLI `scoltra incident ack <incident>`
- Returns `id`, `workspaceId`, `subject`, `monitor`, `check`, `state`, `status`, `summary`, `latest`, `opened_at`, `started_at`, `worsened_at`, `resolved_at`, `acknowledged_by`, `acknowledged_at`, `notes`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `incident` | string | yes | Incident id (inc_...) |

Example (Take ownership): `{"incident":"inc_01JF2Q8M4T"}`

### `incident_note`

Append an entry to the record of an incident and return the incident. Give kind to say what the entry is: found for something observed, did for an action taken, said for something told to somebody. An entry without a kind reads as said. An entry is never changed afterwards. Use to record findings or actions during triage.

- Effect: write, not idempotent (send an idempotency key). Scope: `incidents:write`.
- MCP `incident_note` · A2A `scoltra.incident.note` · REST `POST /v1/incidents/{incident}/notes`
- CLI `scoltra incident note <incident> <text> [--kind <found|did|said>]`
- Returns `id`, `workspaceId`, `subject`, `monitor`, `check`, `state`, `status`, `summary`, `latest`, `opened_at`, `started_at`, `worsened_at`, `resolved_at`, `acknowledged_by`, `acknowledged_at`, `notes`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `incident` | string | yes | Incident id (inc_...) |
| `text` | string | yes |  |
| `kind` | `found` \| `did` \| `said` | no | What the entry is. Absent: said |

Example (Record an action): `{"incident":"inc_01JF2Q8M4T","text":"CDN purge started","kind":"did"}`

### `incident_window`

Return one incident with the time whose results are kept with it: `from` is 15 minutes before the first failure, and `to` is when it was resolved, or now, and at most 7 days after the first failure. The results of its site in that time stay for as long as the incident does, whatever the plan keeps otherwise: read them with incident_results. `seen` is what each location last reported for the check the incident is about. `checks` counts every result in that time for each check of the site, with how many were in each state and the newest one: use it for totals, because incident_results returns pages. `locations` gives the name of each location by the label a result carries as `probe`. `where_to_look` comes from fixed rules about that evidence and is absent when no rule applies. Use when triaging an incident, before incident_results. It needs incidents:read and results:read.

- Effect: read, idempotent. Scope: `incidents:read`.
- MCP `incident_window` · A2A `scoltra.incident.window` · REST `GET /v1/incidents/{incident}/window`
- CLI `scoltra incident window <incident>`
- Returns `incident`, `from`, `to`, `seen`, `checks`, `locations`, `where_to_look`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `incident` | string | yes | Incident id (inc_...) |

Example (What is kept around one incident): `{"incident":"inc_01JF2Q8M4T"}`

### `incident_results`

Return the results of the site of an incident, of every check, from 15 minutes before the first failure until it was resolved, oldest first. With `check`, only the results of that check. With `order` newest, the newest first: on an incident that has run for days, that is how to reach what the site does now without reading every page. Use to see what happened before and during an incident, and to check a finding against the measurements. An incident that is not about a site has none. It needs incidents:read and results:read.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `incident_results` · A2A `scoltra.incident.results` · REST `GET /v1/incidents/{incident}/results`
- CLI `scoltra incident results <incident> [--limit <limit>] [--check <uptime|tls|domain|dns|crawl|sitemap|perf|readiness>] [--order <oldest|newest>] [--after <after>] [--all]`
- Returns `results`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `incident` | string | yes | Incident id (inc_...) |
| `limit` | integer | no |  Default `500`. |
| `check` | `uptime` \| `tls` \| `domain` \| `dns` \| `crawl` \| `sitemap` \| `perf` \| `readiness` | no | Only the results of this check |
| `order` | `oldest` \| `newest` | no | Which end to start from Default `"oldest"`. |
| `after` | string | no | next_cursor from the previous page, read with the same check and order |

Example (The readings around one incident): `{"incident":"inc_01JF2Q8M4T"}`

## report

### `report_links`

Return the latest crawl of a monitor: every page and asset checked, with status, the page that linked to it, and any issue (broken, mixed_content, refused). Rows with an issue come first. expected and reached show how much of the site the crawl saw. Use when the user asks which links are broken or where mixed content is.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `report_links` · A2A `scoltra.report.links` · REST `GET /v1/monitors/{monitor}/reports/links`
- CLI `scoltra report links <monitor> [--[no-]issues-only] [--limit <limit>]`
- Returns `monitor`, `result`, `checked_at`, `expected`, `reached`, `total`, `truncated`, `skipped`, `rows`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `issues_only` | boolean | no | Only rows with an issue Default `false`. |
| `limit` | integer | no |  Default `200`. |

Example (Broken links and mixed content): `{"monitor":"staging-example-com","issues_only":true}`

### `report_sitemap`

Return the latest sitemap check of a monitor: robots.txt status, each sitemap document (where it was found, HTTP status, urlset or sitemapindex or invalid, the parse error, entry count), the number of pages listed and a sample of them. Use when the user asks whether the sitemap is valid or what it lists.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `report_sitemap` · A2A `scoltra.report.sitemap` · REST `GET /v1/monitors/{monitor}/reports/sitemap`
- CLI `scoltra report sitemap <monitor>`
- Returns `monitor`, `result`, `checked_at`, `robots_status`, `documents`, `pages`, `truncated`, `sample`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |

Example (Sitemap health): `{"monitor":"staging-example-com"}`

### `report_perf`

Return the latest perf check of a monitor, measured with the pinned sitespeed.io. For each page: Browsertime timings in ms as medians and per run (ttfb_ms, fcp_ms, lcp_ms, tbt_ms, si_ms, visual milestones, fully_loaded_ms; cls unitless); Lighthouse version, form factor, number of runs and final URL, median scores 0 to 100 (performance, accessibility, best_practices, seo), metrics, and the audits that did not pass with estimated savings; page weight and requests by content type and by first or third party; Coach scores (performance, privacy, best_practice) and advice; the Lighthouse scores and metrics over their threshold; and errors. The verdict judges the Lighthouse numbers. Use when the user asks how fast a site is, what slows it down, or why a perf check warns.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `report_perf` · A2A `scoltra.report.perf` · REST `GET /v1/monitors/{monitor}/reports/perf`
- CLI `scoltra report perf <monitor>`
- Returns `monitor`, `result`, `checked_at`, `tool`, `pages`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |

Example (Lighthouse, timings, page weight and advice): `{"monitor":"staging-example-com"}`

### `report_readiness`

Return whether search engines and AI assistants can open, index and quote the pages of a site, as its last complete crawl found them. The readiness check is off until check_configure turns it on for the monitor. Findings come in three groups: closed (a page that search or AI search cannot open, index or quote), fix (things to improve; they never alert) and note (nothing to repair, such as a page that names another address as the original). Each finding has its reason, the source of the rule, the number of pages and at most 25 addresses; `listed` says when that is not all of them, so do not take such a list for the whole. closed_since lists the pages that were open in an earlier crawl and are closed now: only those make the check a warning, until they are open again, removed from the site with every link to them, or accepted with exception_add. gone lists pages that were open and that the last crawl did not find; without it nobody can say, so do not report that nothing is gone. crawlers shows what robots.txt keeps out; the ones for training are shown only and are never a fault. not_seen lists what this check cannot know, so tell the user when it matters. There is no score. Use when the user asks whether search engines, ChatGPT, Claude or Perplexity can read a site, about noindex, robots.txt, canonical addresses or structured data, or why a readiness check warns.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `report_readiness` · A2A `scoltra.report.readiness` · REST `GET /v1/monitors/{monitor}/reports/readiness`
- CLI `scoltra report readiness <monitor> [--group <closed|fix|note>]`
- Returns `monitor`, `result`, `checked_at`, `pages`, `open`, `accepted`, `unknown`, `limited`, `compared_with`, `gone`, `robots_status`, `closed_since`, `closed_since_total`, `closed_since_listed`, `crawlers`, `structured_data`, `findings`, `not_seen`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `group` | `closed` \| `fix` \| `note` | no | Return the findings of one group only |

Example (What is closed, and what to fix): `{"monitor":"staging-example-com"}`

## exception

### `exception_add`

Accept one readiness rule for the pages that match a path, with a reason, and return the exception. Later reports leave those pages out of the finding, and pages that closed and are accepted no longer hold the incident open. The exception is about the path, so it also covers pages that match it later. A monitor can have at most 100 exceptions. Use when the user says that a finding is on purpose, such as a noindex on thank-you pages; ask them for the reason when they did not give one.

- Effect: write, not idempotent (send an idempotency key). Scope: `monitors:write`.
- MCP `exception_add` · A2A `scoltra.exception.add` · REST `POST /v1/monitors/{monitor}/exceptions`
- CLI `scoltra exception add <monitor> <rule> <path> --reason <reason>`
- Returns `id`, `monitor`, `rule`, `path`, `reason`, `created_by`, `created_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `rule` | `status` \| `robots-search` \| `noindex` \| `nosnippet` \| `robots-ai` \| `title-missing` \| `title-duplicate` \| `description-missing` \| `description-duplicate` \| `canonical-broken` \| `copy-without-canonical` \| `sitemap-closed` \| `sitemap-redirect` \| `sitemap-no-date` \| `no-internal-link` \| `link-to-redirect` \| `data-unreadable` \| `needs-javascript` | yes | The rule of the finding, as report_readiness has it |
| `path` | string | yes | Path on the site, without a query: `/thanks` (only that address), `/drafts/*` (one part) or `/drafts/**` (`/drafts` and everything below it) |
| `reason` | string | yes | Why it is on purpose, for whoever reads this later |

Example (Pages that are closed on purpose): `{"monitor":"staging-example-com","rule":"noindex","path":"/thanks/**","reason":"Thank-you pages stay out of search"}`

### `exception_list`

Return the readiness exceptions of a monitor, oldest first, each with its rule, path, reason, and who added it and when. Use to see what is left out of the readiness report, or to find the id for exception_remove.

- Effect: read, idempotent. Scope: `monitors:read`.
- MCP `exception_list` · A2A `scoltra.exception.list` · REST `GET /v1/monitors/{monitor}/exceptions`
- CLI `scoltra exception list <monitor>`
- Returns `exceptions`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |

Example (What is accepted): `{"monitor":"staging-example-com"}`

### `exception_remove`

Remove a readiness exception of a monitor and return what was removed. The next report lists the pages again. Pages that are closed already do not open an incident; one that closes later does. Use when the user no longer wants a finding left out.

- Effect: destructive, not idempotent (send an idempotency key). Scope: `monitors:write`.
- MCP `exception_remove` · A2A `scoltra.exception.remove` · REST `DELETE /v1/monitors/{monitor}/exceptions/{exception}`
- CLI `scoltra exception remove <monitor> <exception> --yes`
- Returns `removed`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `monitor` | string | yes | Monitor slug (e.g. staging-example-com) or id (mon_...) |
| `exception` | string | yes | Exception id (exc_...), from exception_list |
| `confirm` | boolean | no | Set to true only after the user has confirmed this destructive action. |

Example (After the user confirmed): `{"monitor":"staging-example-com","exception":"exc_01J00000000000000000000000","confirm":true}`

## domain

### `domain_list`

List the domains of this workspace and whether each is verified, covered by an agreement, or pending verification, with its TXT record. A verified domain must keep that record: it is looked up every day, and a missing one is shown here. Crawl, sitemap and perf checks need a verified or agreed domain. Use to see why a content check cannot be enabled.

- Effect: read, idempotent. Scope: `monitors:read`.
- MCP `domain_list` · A2A `scoltra.domain.list` · REST `GET /v1/domains`
- CLI `scoltra domain list`
- Returns `domains`.

No input.

Example (Every domain): `{}`

### `domain_claim`

Claim a domain for this workspace and return the TXT record (name and value) to publish in its DNS. Calling it again returns the same record. Verifying a domain also covers its subdomains. Then call domain_verify. Use when check_configure refuses a crawl, sitemap or perf check with consent_required.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `domain_claim` · A2A `scoltra.domain.claim` · REST `POST /v1/domains`
- CLI `scoltra domain claim <domain>`
- Returns `domain`, `ownership`, `record`, `requested_at`, `verified_at`, `agreed_at`, `missing_since`, `stops_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name, e.g. example.com |

Example (Prove control of example.com): `{"domain":"example.com"}`

### `domain_verify`

Look up the TXT record from domain_claim in public DNS and, when it holds the value, mark the domain verified and return it. Fails with conflict while the record is not visible yet; DNS changes can take minutes. The details of the conflict say in reason what DNS held: absent (no TXT record at the name), other_value (records there, none with the value), doubled_name (the DNS host added the domain to the name by itself, and found_at is the name that holds the value) or unreadable. Leave the record in DNS afterwards. Use after publishing it, or after publishing it again.

- Effect: write, idempotent. Scope: `monitors:write`.
- MCP `domain_verify` · A2A `scoltra.domain.verify` · REST `POST /v1/domains/{domain}/verify`
- CLI `scoltra domain verify <domain>`
- Returns `domain`, `ownership`, `record`, `requested_at`, `verified_at`, `agreed_at`, `missing_since`, `stops_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name, e.g. example.com |

Example (Finish verifying example.com): `{"domain":"example.com"}`

## apikey

### `apikey_list`

List the API keys of this workspace that are not revoked, with their name, scopes, maker, last use and expiry. Use to find the id of a key, or a key nobody uses. It never returns a key itself.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `apikey_list` · A2A `scoltra.apikey.list` · REST `GET /v1/api-keys`
- CLI `scoltra apikey list [--limit <limit>] [--after <after>] [--all]`
- Returns `keys`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `50`. |
| `after` | string | no | next_cursor from the previous page |

Example (Every key): `{}`

### `apikey_create`

Make an API key for this workspace and return it. The token is shown once and cannot be read again, so put it where it will be used at once, and not in a chat or a file under version control. A key cannot have scopes its maker lacks, or outlive the key that made it. Use when the user wants a script, a CI job or an agent to have access.

- Effect: write, not idempotent (send an idempotency key). Scope: `workspace:write`.
- MCP `apikey_create` · A2A `scoltra.apikey.create` · REST `POST /v1/api-keys`
- CLI `scoltra apikey create <name> [--scopes <scopes>] [--expires-in-days <expires_in_days>]`
- Returns `id`, `name`, `key_start`, `scopes`, `created_by`, `created_at`, `last_used_at`, `expires_at`, `token`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `name` | string | yes | Where the key will be used, e.g. github-actions |
| `scopes` | array | no | What the key may do; defaults to every scope you have except workspace:write and members:write |
| `expires_in_days` | integer | no | Days until the key stops working; without it the key has no end date |

Example (A read-only key for CI): `{"name":"github-actions","scopes":["monitors:read","results:read"],"expires_in_days":90}`

### `apikey_revoke`

Revoke an API key by id and return what was revoked. Whatever uses the key loses access at once. This cannot be undone. Use when a key has leaked or is no longer needed, after the user confirmed which key.

- Effect: destructive, not idempotent (send an idempotency key). Scope: `workspace:write`.
- MCP `apikey_revoke` · A2A `scoltra.apikey.revoke` · REST `DELETE /v1/api-keys/{apikey}`
- CLI `scoltra apikey revoke <apikey> --yes`
- Returns `removed`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `apikey` | string | yes | API key id (key_...) |
| `confirm` | boolean | no | Set to true only after the user has confirmed this destructive action. |

Example (After the user confirmed): `{"apikey":"key_01J00000000000000000000000","confirm":true}`

## member

### `member_list`

List the people in this workspace with their address, role and whether they get alert email. Use to see who has access, or to find the id of a member. People who are invited and have not signed in yet are in invite_list.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `member_list` · A2A `scoltra.member.list` · REST `GET /v1/members`
- CLI `scoltra member list [--limit <limit>] [--after <after>] [--all]`
- Returns `members`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `50`. |
| `after` | string | no | next_cursor from the previous page |

Example (Everybody): `{}`

### `member_invite`

Send an invitation to an email address and return it. The person joins when they sign in with exactly that address, within 7 days. Inviting an address again replaces its earlier invitation and sends a new email. A workspace can send 20 in 24 hours, and 3 to one address. A key or token needs every scope of the role it gives. Use when the user names somebody who should have access, after they gave the address themselves.

- Effect: write, not idempotent (send an idempotency key). Scope: `members:write`.
- MCP `member_invite` · A2A `scoltra.member.invite` · REST `POST /v1/invites`
- CLI `scoltra member invite <email> [--role <admin|member>]`
- Returns `id`, `email`, `role`, `invited_by`, `created_at`, `expires_at`, `email_status`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `email` | string | yes | Address the person signs in with |
| `role` | `admin` \| `member` | no | admin can also manage members and API keys. An owner is made with member_role Default `"member"`. |

Example (Invite a member): `{"email":"dana@example.com"}`

### `member_role`

Change the role of a member. API keys they made lose the scopes the new role does not have, at once and for good, and a key with none left is revoked. Only an owner can make or change an owner, and a workspace keeps at least one. A key or token needs every scope of the role it gives. Use when the user wants somebody to have more or less access.

- Effect: write, idempotent. Scope: `members:write`.
- MCP `member_role` · A2A `scoltra.member.role` · REST `PATCH /v1/members/{member}`
- CLI `scoltra member role <member> <role>`
- Returns `member`, `keys_narrowed`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `member` | string | yes | Member id (usr_...), from member_list |
| `role` | `owner` \| `admin` \| `member` | yes | The new role |

Example (Make an admin): `{"member":"usr_01J00000000000000000000000","role":"admin"}`

### `member_alerts`

Turn the alert email of this workspace on or off for yourself and return your membership. Nobody can do it for somebody else. A key acts for the person who made it. Use when the user wants to stop or start getting alerts.

- Effect: write, idempotent. Scope: `incidents:write`.
- MCP `member_alerts` · A2A `scoltra.member.alerts` · REST `PATCH /v1/alerts`
- CLI `scoltra member alerts <alerts>`
- Returns `id`, `email`, `role`, `alerts`, `joined_at`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `alerts` | `on` \| `off` | yes | Whether you get alert email |

Example (Stop the emails): `{"alerts":"off"}`

### `member_remove`

Remove a member and return who was removed. They are signed out, the API keys they made in this workspace are revoked, and the open invitations they sent are withdrawn. The last owner cannot be removed. Use when somebody should no longer have access, after the user confirmed who.

- Effect: destructive, not idempotent (send an idempotency key). Scope: `members:write`.
- MCP `member_remove` · A2A `scoltra.member.remove` · REST `DELETE /v1/members/{member}`
- CLI `scoltra member remove <member> --yes`
- Returns `removed`, `keys_revoked`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `member` | string | yes | Member id (usr_...), from member_list |
| `confirm` | boolean | no | Set to true only after the user has confirmed this destructive action. |

Example (After the user confirmed): `{"member":"usr_01J00000000000000000000000","confirm":true}`

## invite

### `invite_list`

List the invitations nobody has accepted yet, with the address, the role, when they end and whether the email was sent. Use to see who has not joined, or to find the id of an invitation.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `invite_list` · A2A `scoltra.invite.list` · REST `GET /v1/invites`
- CLI `scoltra invite list [--limit <limit>] [--after <after>] [--all]`
- Returns `invites`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `50`. |
| `after` | string | no | next_cursor from the previous page |

Example (Every open invitation): `{}`

### `invite_revoke`

Withdraw an open invitation and return it. Its link stops working. Inviting the same address again is always possible. Use when an invitation went to the wrong address or is no longer wanted.

- Effect: write, not idempotent (send an idempotency key). Scope: `members:write`.
- MCP `invite_revoke` · A2A `scoltra.invite.revoke` · REST `DELETE /v1/invites/{invite}`
- CLI `scoltra invite revoke <invite>`
- Returns `removed`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `invite` | string | yes | Invitation id (inv_...), from invite_list |

Example (Withdraw one): `{"invite":"inv_01J00000000000000000000000"}`

## connection

### `connection_list`

List the connections of this workspace, newest first: each client, such as an agent over MCP, that a member connected with their own sign-in, with who it acts as and when it was last used. A connection can do what its person can do, or only read when `read_only` is true. API keys are not connections: apikey_list has those. Use to see which agents can act here, or to find the id of one to end.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `connection_list` · A2A `scoltra.connection.list` · REST `GET /v1/connections`
- CLI `scoltra connection list [--limit <limit>] [--after <after>] [--all]`
- Returns `connections`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `100`. |
| `after` | string | no | next_cursor from the previous page |

Example (The newest connections that work): `{}`

### `connection_end`

End a connection by id and return what was ended. Every token of that connection is refused from the next request on, on every surface and in every workspace of the person, and the person has to connect the client again to use it. `reconnect` says whether that works now, and what to do when it does not. This cannot be undone. A person signed in on the web can end the connections they made, and a client can end its own, which is the one that makes this call. To end any other the caller needs the members:write scope, and so does every API key. Use when a client should no longer act here, after the user confirmed which.

- Effect: destructive, not idempotent (send an idempotency key). Scope: `incidents:write`.
- MCP `connection_end` · A2A `scoltra.connection.end` · REST `DELETE /v1/connections/{connection}`
- CLI `scoltra connection end <connection> --yes`
- Returns `removed`, `reconnect`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `connection` | string | yes | Connection id (con_...), from connection_list |
| `confirm` | boolean | no | Set to true only after the user has confirmed this destructive action. |

Example (After the user confirmed): `{"connection":"con_01J00000000000000000000000","confirm":true}`

## audit

### `audit_list`

Return recent audited writes in this workspace with actor, surface, capability and outcome. Use to see who changed what. Pass outcome error to see only the writes that were refused or failed.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `audit_list` · A2A `scoltra.audit.list` · REST `GET /v1/audit`
- CLI `scoltra audit list [--limit <limit>] [--before <before>] [--outcome <ok|error>] [--all]`
- Returns `events`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `50`. |
| `before` | string | no | next_cursor from the previous page |
| `outcome` | `ok` \| `error` | no | Only the writes that ended so |

Example (Last 20 writes): `{"limit":20}`

## workspace

### `workspace_export`

Return every record of this workspace, page by page: its settings, members, monitors, heartbeats, domains, API keys without the keys themselves, incidents and their notices, reports, hourly summaries, results and audit log. Use when the user wants a copy of all their data; for one question, use the list tools. It needs workspace:write and every read scope.

- Effect: read, idempotent. Scope: `workspace:write`.
- MCP `workspace_export` · A2A `scoltra.workspace.export` · REST `GET /v1/export`
- CLI `scoltra workspace export [--limit <limit>] [--after <after>] [--all]`
- Returns `records`, `next_cursor`.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `limit` | integer | no |  Default `100`. |
| `after` | string | no | next_cursor from the previous page |

Example (The first page): `{}`

## watch

### `watch_get`

Return in one answer the open incidents, the state of every site, how many checks of each kind ran in the last 24 hours and what they said, and every site, check and heartbeat that is paused or switched off. Use to answer "is everything fine" with the proof and its gaps: clear means clear for what is watched, and not_watched is the rest. It needs monitors:read, results:read and incidents:read.

- Effect: read, idempotent. Scope: `results:read`.
- MCP `watch_get` · A2A `scoltra.watch.get` · REST `GET /v1/watch`
- CLI `scoltra watch get`
- Returns `as_of`, `since`, `state`, `quiet_since`, `last_check_at`, `incidents`, `sites`, `checks`, `heartbeats`, `not_watched`.

No input.

Example (Is everything fine, and how do you know): `{}`

## plan

### `plan_get`

Return the plan of this workspace, its price and limits, how much of them is used, and which monitors are paused because the plan has no room for them. Use after a plan_limit error, or before you add many sites.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `plan_get` · A2A `scoltra.plan.get` · REST `GET /v1/plan`
- CLI `scoltra plan get`
- Returns `plan`, `version`, `price`, `limits`, `uses`, `paused_by_plan`, `subscription`, `history_shortens_at`.

No input.

Example (The plan and what is left of it): `{}`

## whoami

### `whoami_get`

Return who you are calling as, the workspace and your scopes. Use to diagnose a forbidden error.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `whoami_get` · A2A `scoltra.whoami.get` · REST `GET /v1/whoami`
- CLI `scoltra whoami get`
- Returns `workspace`, `actor`, `surface`, `scopes`, `read_only`.

No input.

Example (Identity): `{}`

## capability

### `capability_list`

Return every capability Scoltra offers with its tool name, summary, effect and required scope. Use to discover what you can do.

- Effect: read, idempotent. Scope: `workspace:read`.
- MCP `capability_list` · A2A `scoltra.capability.list` · REST `GET /v1/capabilities`
- CLI `scoltra capability list`
- Returns `capabilities`.

No input.

Example (Discover capabilities): `{}`
