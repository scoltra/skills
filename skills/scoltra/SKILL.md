---
name: scoltra
description: Checks and manages website health with Scoltra, which watches sites from outside their own network (uptime, TLS certificates, domain expiry, DNS, broken links, mixed content, sitemaps, page speed, incidents) and whether scheduled jobs such as backups still run. Use when the user asks whether a site is up or healthy, what is down, whether a cron job or backup ran, which links are broken, whether a sitemap is valid, when a certificate or domain expires, wants to start, pause or stop watching a site, verify a domain, acknowledge or annotate an incident, asks who changed a monitor, or names Scoltra.
---

# Scoltra

Scoltra watches websites from outside their infrastructure and keeps the evidence for every result. It also watches scheduled jobs: each job reports to its own heartbeat.

## Connect

Every capability is one operation with the same name and the same JSON on four surfaces. Use the first one that is available:

1. MCP tools. Tool names are `<noun>_<verb>`, such as `monitor_list`. Clients often add a prefix (Claude Code shows `mcp__scoltra__monitor_list`), so match on the `<noun>_<verb>` ending.
2. The CLI, if `scoltra` is on the path: `scoltra <noun> <verb> --json`. Exit codes are in [CONNECT.md](CONNECT.md).
3. REST with curl, using the OpenAPI description at `/v1/openapi.json`. REST writes need an `Idempotency-Key` header.
4. A2A: skill `scoltra.<noun>.<verb>`, sent as a DataPart `{"capability": "monitor_list", "input": {}}`.

The API key goes in `Authorization: Bearer <key>` (CLI: the `SCOLTRA_TOKEN` environment variable). Setup for each client, and how to keep the key safe, is in [CONNECT.md](CONNECT.md).

The workflows below name capabilities by `<noun>_<verb>`. Every input and output field, the REST path and the CLI usage for each one is in [REFERENCE.md](REFERENCE.md).

## Read states exactly

Every result has one of five states. Use these words exactly when you report to a person.

| State | Meaning | What to say |
| --- | --- | --- |
| `clear` | The check passed. | "Clear." Nothing else is needed. |
| `warning` | Degraded but up, e.g. slow, or a certificate expires soon. | "Warning" plus the evidence and the time. |
| `down` | Failing. A result is one probe's verdict; an open incident means probes at two locations agreed, or a job reported to its heartbeat that it failed or did not report in time. | "Down" plus what failed, from where, and when. |
| `incomplete` | The check could not see enough. | Say why, from `incomplete_reason`. Never call it clear. |
| `paused` | The monitor or heartbeat is paused on purpose. | "Paused." |

`incomplete_reason` tells you why a result is incomplete:

- `coverage`: the crawl reached too little of the site, for example "403 on 212 of 240 URLs". The site may be fine; the crawler was blocked. Recommend allowlisting the crawler. Do not report the site as down.
- `no_data`: the source returned nothing, for example no domain expiry from RDAP. Say the expiry is unknown, not healthy.
- `probe_error`: our own probe failed. This is not evidence about the site, and it never pages the owner.

## Workflows

### "Is my site up?"

1. Find the monitor: `monitor_list`, or `monitor_get` with the slug. The slug is made from the host, port and path, lower case, with every other character as a dash: `https://staging.example.com/app` becomes `staging-example-com-app`.
2. Read recent results: `result_list` with `monitor` and, if relevant, `check: "uptime"`.
3. Report the newest state, the one-line `summary`, and the time from `checked_at`. For `down`, `warning` or `incomplete`, quote the evidence (probe, status, latency).
4. A single `down` result is one probe's view. Check `incident_list` before you tell the user the site is down for everyone.

Done when you have reported a state with its `checked_at` time, or said that the monitor has no results yet.

### "What is down right now?"

1. `incident_list` with `status: "open"`. Incidents are listed open first.
2. For each, report state, monitor, summary and `opened_at`. Mention who acknowledged it, if anyone.
3. If the list is empty, say "Nothing is down."

### Triage an incident

1. `incident_get` for the timeline and notes.
2. `result_list` for the monitor to see the evidence around `opened_at`.
3. When the user takes ownership, call `incident_ack`. It is safe to repeat.
4. Record findings with `incident_note`. Notes are permanent; write them as facts with times.

### Start watching a site

1. `monitor_add` with the URL. Uptime, domain and DNS checks start enabled, and TLS too for an https URL.
2. Crawl, sitemap and perf checks need a verified domain or a monitoring agreement. If `check_configure` returns `consent_required`, follow "Verify a domain". Never enable those checks for a site the user does not control.
3. Report the slug and which checks are enabled.

Done when `monitor_get` returns the monitor. Until the probes have run its checks, `result_list` returns nothing for it.

### Verify a domain

1. `domain_claim` with the domain (for example `example.com`; verifying it also covers `www.example.com` and every other subdomain). It returns a TXT record: a `name` and a `value`.
2. Ask the user to publish exactly that TXT record at their DNS provider. Do not guess the provider or try to publish it yourself.
3. When the user says it is published, call `domain_verify`. `conflict` means public DNS does not show the value yet, and the details of the error say in reason what DNS held: absent (no TXT record at the name), other_value (records are there, none with the value), doubled_name (the DNS provider added the domain to the name by itself; found_at is the name that holds the value, so shorten the name of the record there) or unreadable. Tell the user which it is. DNS changes can take minutes, so wait and call it again. Calling `domain_claim` again returns the same record.
   Tell the user to leave the record in DNS: it is looked up every day. When it is gone for a day, they get a warning.
   Six days later crawl, sitemap and perf checks stop too. `domain_list` then shows `missing_since` and `stops_at`. To repair it, publish the same record again and call `domain_verify`.
4. Then `check_configure` can enable crawl and sitemap. `domain_list` shows each domain's state.

Done when `domain_list` shows the domain as verified.

### "Which links are broken?"

1. `report_links` with `issues_only: true`. Each row has the URL, its status or failure, and `referrer`: the page that links to it. Tell the user to fix the link on the referrer page. `…` in a URL stands for a value that is not stored, because it can be private: query values, codes in the path. For a redirect to another site, `final_url` names only that site.
2. `issue: mixed_content` rows list the `mixed` subresources an https page loads over plain http.
3. `issue: refused` means the site refused the crawler (401, 403, 429) for that URL; it is not a broken link. If `reached` is far below `expected`, the crawl was blocked or limited; say so instead of calling the site healthy.

### "Can Google and ChatGPT read my site?"

1. The check is off until somebody turns it on for the monitor. Enable the crawl first (see "Verify a domain"), then `check_configure` with `check: "readiness"` and `enabled: true`. It runs with every crawl, and it cannot run when the crawl logs in to the site.
2. `report_readiness` after the next complete crawl. To start one now, call `check_run` with `check: "readiness"`. Begin with `closed_since` (pages that were open before) and the findings in the group `closed`.
3. A finding lists at most 25 addresses. When there are more, `listed` says so, such as `25 of 27 listed`: tell the user the full number in `pages`.
4. Ask whether a closed page is closed on purpose. If so, `exception_add` with the `rule` of the finding, the path and the reason the user gives. One exception covers one rule. The finding stays in the report until the next complete crawl: do not add it again.
5. Findings in the group `note` need no repair. One of them, `canonical-elsewhere`, lists pages that name another address as the original.
6. Say what `not_seen` lists when it matters, such as a firewall that refuses the real crawlers. There is no score, and the report does not show rankings or citations: do not make up either.

Done when each closed page is open again or accepted.

### "Is the sitemap valid?"

1. `report_sitemap`. Each document says where it was found (`robots` for robots.txt, `conventional` for /sitemap.xml, `index` for a child of a sitemap index), its HTTP status, and whether it is a `urlset`, a `sitemapindex` or `invalid` with the parse `error`.
2. A child sitemap that fails makes the check a warning even when the index is fine. Name the failing document.

### Stop watching a site

1. Prefer `monitor_pause`. It keeps history and can be undone with `monitor_resume`.
2. `monitor_remove` cannot be undone. Call it only when the user explicitly asks to remove the monitor.

How the user confirms a removal depends on the surface:

- MCP (protocol 2026-07-28): the server asks the user a confirmation question itself. Show it to the user and answer only with what they say. A `confirm` field sent up front does not skip the question.
- MCP on a 2025-era connection: destructive tools refuse, because the connection cannot carry the question. Use the CLI or REST instead.
- CLI, REST and A2A: after the user agrees, pass `confirm: true` (CLI `--yes`).

### Watch a cron job, backup or worker

1. Ask when the job runs and how long it takes. `heartbeat_add` with a `name` and either `interval_seconds` or `cron` with a `timezone`. Set `grace_seconds` to longer than the job takes, or a normal run is reported as late.
2. It returns `ping_url` once. The address is a secret: give it to the user and store it nowhere else. If it is lost, `heartbeat_rotate` makes a new one.
3. The job calls it after it ran. This reports a failure too, because it sends the exit code:

   ```bash
   /path/to/job; curl -fsS -m 10 --retry 5 -o /dev/null "$PING_URL/$?"
   ```

   To have runs that hang reported, also call `$PING_URL/start` before the job, and set `max_run_seconds`.
4. Never send the output of the job. It is not stored.

Done when `heartbeat_get` returns `clear` after the first run. Until then it is `incomplete`: say that it has not reported yet, not that it works.

### "Did the backup run?"

1. `heartbeat_list`, or `heartbeat_get` with the slug. Report the state, `last_success_at` and, when it is down, the `summary`.
2. `fault` says why it is down: `late` means that nothing arrived, so the job may not have run at all. `failed` means that the job said so. `overrun` means that a run began and did not end in time. The reason for a failure is in the log of the job on its own machine.
3. Only a success ends the incident. Prefer `heartbeat_pause` when a job is off on purpose; `heartbeat_remove` cannot be undone.

### "What does our plan allow?"

1. `plan_get`. `limits` is what the plan allows, `uses` what is taken. A site is one hostname, with all of its checks.
2. Monitors in `paused_by_plan` were paused because the plan has no room for them. They do not start again by themselves when a place becomes free. To swap one in, pause another site, then call `monitor_resume`.

### "Who changed this?"

1. `audit_list`. Each write records the actor, the surface (rest, mcp, a2a, cli, web), the capability and the outcome.

## Gotchas

- Never report a site as up because a call failed or returned nothing. A failed call tells you nothing about the site.
- On a read, CLI exit codes 10 to 13 report a state. Read the JSON before you treat a non-zero exit as an error.
- An open incident of a site already means probes at two locations agreed. Do not ask the user to check from another location first.
- A new monitor has no results until the probes have run its checks. Say so instead of reporting a state.
- Writes that are not idempotent take an idempotency key, so a retry does not act twice. Error codes, what to do about each, and how to send the key are in [ERRORS.md](ERRORS.md).
