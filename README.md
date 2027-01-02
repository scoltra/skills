# Scoltra for AI agents

[Scoltra](https://scoltra.com) checks your websites from outside your own network: uptime, TLS certificates, domain expiry, DNS, broken links, sitemaps and page speed. It also notices when a backup or another scheduled job fails or doesn't run.

This repository connects an AI agent to Scoltra and teaches it how to read the results. You need a Scoltra account. [Three sites are free](https://scoltra.com/pricing), without a card.

## What is in it

- The address of Scoltra's MCP server, `https://mcp.scoltra.com/mcp`. Your client opens a page where you sign in.
- The skill `scoltra`, for questions about sites, incidents, broken links, certificates and jobs.
- The skill `scoltra-setup`, which finds the sites a project serves and proposes what to watch. It adds only what you approve.

There are no hooks and no programs in it. Your agent sends its requests to `mcp.scoltra.com`. The skill also describes Scoltra's command line and REST API, which use `cp.scoltra.com` and an API key that you make yourself. `scoltra-setup` reads the files of the project you run it in to find public addresses, and asks before it writes to `AGENTS.md` or `CLAUDE.md`.

## Install

In Claude Code:

```bash
claude plugin marketplace add scoltra/skills
claude plugin install scoltra@scoltra
```

For Codex, Cursor, VS Code, Gemini CLI and ChatGPT, follow [Set up an AI client](https://scoltra.com/docs/clients). That page also says which clients have been tested.

## Ask it

- What is down right now, and since when?
- Which links are broken on our site, and on which pages are they?
- Did last night's backup run?
- Start watching these three sites.

## What an agent may do

A connected agent acts as you and can never do more than you can. In your Scoltra workspace, its tools can change these things:

- Sites and jobs: add, change, pause, resume and delete them, run a check now, and replace a job's secret address.
- Domains: claim one and check its DNS record.
- Incidents: acknowledge them and add notes.
- Send: email an invitation to a person you name. You can also turn your own alert email on or off.
- Access: invite and remove members, change their roles, withdraw invitations, create and revoke API keys, and end the connections of other apps.
- Publish: turn on a public status badge for a job. Anyone with its address can see it.
- Export: read out everything the workspace holds.

The agent must get your confirmation before it deletes a site or a job, removes a member, revokes an API key or ends a connection. The tools can't pay, buy or change your plan, and they can't change your websites. Every change is in the audit log.

If the agent should only look, connect it at `https://mcp.scoltra.com/mcp/read-only` instead. Scoltra refuses every change there.

## Limits worth knowing

- Broken-link, sitemap and page speed checks need a domain you have verified with a DNS record.
- Page speed needs a paid plan.
- All check locations are in the United States.

## Help

Read the [documentation](https://scoltra.com/docs) or write to hello@scoltra.com. Report security problems to security@scoltra.com.

The files here are licensed under Apache-2.0. The Scoltra service has its own [terms](https://scoltra.com/terms) and [privacy policy](https://scoltra.com/privacy).
