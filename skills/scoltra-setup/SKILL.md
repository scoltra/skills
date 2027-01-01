---
name: scoltra-setup
description: Sets up Scoltra monitoring for the sites this project serves. It finds the sites in the repository, proposes monitors, creates the ones the user approves, and records them in AGENTS.md or CLAUDE.md. Use once per project, when the user asks to set up Scoltra or monitoring for this project.
disable-model-invocation: true
---

# Set up Scoltra for this project

Run these steps in order. Each step ends with a check. Do not go on until it passes.

Ask the user one question at a time. Put your recommended answer first, with one line on why.

## 1. Connect

Call `whoami_get`. If no Scoltra tools, CLI or key are available, follow CONNECT.md in the `scoltra` skill, or ask the user for a key.

Done when `whoami_get` returns a workspace, and the scopes include `monitors:read`, `monitors:write` and `workspace:read`.

## 2. Find the sites

Look in the repository for the public hostnames this project serves:

- `CNAME` files, and deploy settings such as `wrangler.toml`, `vercel.json`, `netlify.toml`, `fly.toml` or `app.yaml`.
- Environment examples (`.env.example`) with an app or site URL. Never read real secrets.
- The `homepage` field in `package.json`, and URLs in the README.

Keep production and staging hosts. Leave out localhost, preview deploys and third-party services.

Done when you have a list of hosts and the file where you found each one.

## 3. Propose monitors

1. Call `monitor_list`, following `next_cursor` until it is empty, and leave out hosts that already have a monitor.
2. Show the user the remaining hosts, where each one came from, and the default checks: uptime, domain and DNS, and TLS for https hosts.
3. Ask which hosts to watch. Recommend production hosts first.

Done when the user has approved a list, or said to watch nothing.

## 4. Create them

Call `monitor_add` once for each approved host. Report each slug.

Crawl, sitemap and perf checks need a verified domain. If the user wants them, follow "Verify a domain" in the `scoltra` skill, then enable them with `check_configure`.

Done when `monitor_list` (all pages) shows every approved host.

## 5. Record them

Ask before you write. Add a section to `AGENTS.md`, or to `CLAUDE.md` if the project has only that file:

```markdown
## Scoltra

This project's sites are watched by Scoltra. Use the `scoltra` skill to check them.

| Site | Monitor slug |
| --- | --- |
| <host> | <slug> |
```

Done when the section is in the file and lists every monitor you created.
