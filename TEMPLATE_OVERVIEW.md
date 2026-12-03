# Deploy and Host n8n 3 on Railway

n8n is a workflow automation platform. You connect apps, APIs and AI
models into workflows that run on triggers, on schedules, or when you
call them. Version 3 is the current major release: legacy nodes were
removed, security defaults got tighter, and self hosting is Docker only.

## About Hosting n8n 3

This template runs the official n8n image on the stable tag,
currently 3.4.2, stated on this page and in the repo, with a
Postgres database. Two services:

- **n8n**: the editor, the API and workflow execution. The only service
  with a public URL.
- **Postgres**: workflows, credentials and execution history, on their
  own volume. This is the state that matters, and it survives
  redeploys. Binary files and community nodes persist on the n8n
  volume across redeploys.

The version is the floating stable tag, so new deploys always get
the newest stable release. The repo records the version it resolved
to on the last live test, and the version watch retests each new
stable release. A redeploy after a new stable release upgrades you
to it, so back up your database before redeploying across a major
version.

## Why Deploy

- You get n8n 3 itself, not an unnamed version. The page and the repo
  state the current version.
- The parts people usually get wrong are already set: the encryption
  key is generated, the public address is wired to your Railway domain,
  and execution data pruning is on, so the database does not grow
  without limit.
- It is a small, honest shape: two services, regular mode, no Redis,
  no worker fleet to feed. You pay for what this page describes.

## What is included

- n8n on the stable tag, currently 3.4.3 (see Status below), from
  the official image `n8nio/n8n`
- **Persistent volume** for n8n's data directory: binary files and
  community nodes survive redeploys, and only one copy of n8n runs
  at a time during a redeploy, so schedule triggers do not fire twice
- Postgres 18 with SSL, from Railway's own Postgres image, on a volume
- A generated encryption key for stored credentials
- Webhook and OAuth callback addresses wired to your Railway domain
- Task runners, built into version 3 (JavaScript Code nodes; the Python
  runner does not start on the official image)
- Execution data pruning: 14 days, at most 10,000 executions

## After you deploy

1. Wait until both services are green.
2. Open the n8n service's public URL.
3. Create the owner account. The first account created owns the
   instance, so do this promptly: the setup page is open to anyone who
   finds the URL first.
4. Open the **n8n** service in Railway, go to **Variables**, and copy
   `N8N_ENCRYPTION_KEY` somewhere safe outside Railway. The warning
   below explains why this cannot wait.
5. Build your first workflow, or import one.

## Back up the encryption key

Credentials you store in n8n are encrypted with `N8N_ENCRYPTION_KEY`,
generated for you at deploy time. Keep a copy of that value somewhere
safe, outside Railway. Never change it: if it changes or is lost, every
stored credential becomes unreadable, and a database backup cannot
recover them, because the backup holds the same encrypted data and the
key is not in it.

## Coming from n8n 1.x or 2.x

Version 3 removes nodes: Function, Function Item, Item Lists, Cron,
Interval, Read PDF, the legacy OpenAI node, and version 1 of the AI
Agent node. Workflows using them will not run until those steps are
rebuilt. If you run 2.39 or later today, open Settings, then Migration
Report on your current instance before upgrading; it lists what the
upgrade affects. Support for 1.x ends on 31 December 2026, and 2.x
keeps security fixes for 12 months from December 2026, when 3.0 went
stable. Back up your database and your current encryption key before
any upgrade. This template is a fresh install; it does not migrate
an existing database.

## Trade-offs, stated plainly

- **Regular mode only.** No queue mode, no workers, no Redis. One
  process serves the editor and runs every execution. That is the
  right default for most self hosted instances. Heavy parallel loads
  are the case for a worker setup, and this template does not pretend
  to be one.
- **Binary files and community nodes persist** on the volume across
  redeploys. Workflows, credentials and execution history live in
  Postgres. On redeploy, Railway keeps one copy of n8n at a time, so
  schedule triggers do not fire twice.
- **Floating stable tag, stated plainly.** New deploys get the
  newest stable release, 3.4.3 today, and a redeploy after a new
  stable release upgrades to it. That includes a future major
  version when one takes the stable tag, so back up before
  redeploying across a major. The page states the current version,
  and each new stable release is live tested. See Status below.
- **You run it.** Database backups, the encryption key backup, and
  watching disk use past the pruning window are yours.

## Status

This template uses the floating **stable** tag (n8nio/n8n:stable),
so new deploys always get the newest stable release. As of
2026-12-03 that is **3.4.3**. n8n 3 went stable on 1 December 2026
(3.4.1). Live tested 2026-12-03 from this page: the deploy reported
Version 3.4.3, the readiness healthcheck passed, the webhook proof
returned before and after an n8n-only restart, and a community node
survived the restart on the persistent volume. The readiness
healthcheck runs on /healthz/readiness with a 600 second timeout:
deploys report healthy only when n8n is actually ready.
The version you are getting is always the newest stable release at
deploy time; the repo records the version it resolved to on the
last live test.

## Common Use Cases

- Hand offs between apps: CRM updates, lead alerts, invoice filing
- Scheduled reports pulled from APIs into a sheet or a chat channel
- Webhook endpoints that glue services together
- AI workflows that summarize, classify and route messages with the
  model you choose

## Dependencies for n8n 3 Hosting

- Postgres (included)
- Nothing else. Model provider keys are optional, and only needed for
  AI nodes.

### Deployment Dependencies

- [n8n repository](https://github.com/n8n-io/n8n)
- [n8n documentation](https://docs.n8n.io/)
- Template source: this repository
