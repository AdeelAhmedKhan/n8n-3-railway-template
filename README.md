# n8n 3 on Railway

Railway template for n8n 3 (pinned release in `N8N_VERSION`, currently
3.3.0), the workflow automation platform from n8n GmbH. The version is
pinned to an exact tag and stated up front, here and on the template page.
A redeploy never pulls a surprise upgrade.

The deployer guide is [TEMPLATE_OVERVIEW.md](TEMPLATE_OVERVIEW.md). The
template definition is [template.json](template.json).

## What you get

Two services:

- **n8n**: the official image, `n8nio/n8n` at the pinned tag, serving
  the editor and the API on port 5678. It carries no volume, on purpose:
  the live test showed Railway mounts volumes root owned while n8n runs
  as an unprivileged user, so a volume on its data directory crash loops
  the app. Everything worth keeping lives in Postgres instead. Local
  files written inside the n8n container do not survive a redeploy.
- **Postgres**: Railway's Postgres 18 image. Workflows, credentials and
  execution history live here, on their own volume.

n8n can run on its built in SQLite database. This template uses Postgres
instead, because Postgres is what n8n itself recommends once an instance
holds real workflows, and because execution history grows fast.

## The defaults, and why

- **Encryption key generated at deploy.** n8n stores the credentials you
  give it (API keys, OAuth tokens) encrypted with `N8N_ENCRYPTION_KEY`.
  The template generates a random key at deploy time. Read the warning
  below before you do anything else.
- **Public address wired for you.** `N8N_HOST`, `N8N_PROTOCOL` and
  `N8N_WEBHOOK_URL` point at your Railway domain, so webhooks and OAuth
  callbacks work from the first boot with nothing to edit. If you attach
  a custom domain later, update all three.
- **Proxy, cookie and bind settings set for Railway.** `N8N_PROXY_HOPS=1`
  and `N8N_SECURE_COOKIE=true` match the single HTTPS proxy Railway puts
  in front of the app, and `N8N_LISTEN_ADDRESS=0.0.0.0` makes the app
  reachable through the gateway. The live test proved the last one the
  hard way: on the default bind the app reported ready and the gateway
  still returned 502.
- **Task runners built in.** Version 3 runs Code node work in separate
  runner processes by default; there is no variable to set. The
  JavaScript runner works on this image. In the live test the Python
  runner did not start in internal mode, because the official image
  carries no Python; treat Python Code nodes as unsupported here.
- **Execution data pruning on.** Every run writes execution data to
  Postgres. Left alone, that table grows until the database is the
  biggest cost of the install. Pruning keeps 14 days and at most 10,000
  executions (`EXECUTIONS_DATA_PRUNE`, `EXECUTIONS_DATA_MAX_AGE=336`,
  `EXECUTIONS_DATA_PRUNE_MAX_COUNT=10000`). Raise the numbers if you
  need longer history, and know that you are trading disk for history.
- **Timezone set to UTC.** `GENERIC_TIMEZONE` controls schedules and
  timestamps. UTC is a neutral default, not a recommendation. Set it to
  your own timezone before you build schedules that fire at local times.

## Back up the encryption key

This is the one warning that matters.

Everything n8n stores for you is encrypted with `N8N_ENCRYPTION_KEY`,
which lives on the n8n service under Variables. Copy it somewhere safe
outside Railway on the day you deploy.

If the key is lost or changed, every stored credential becomes
unreadable. There is no recovery path. A database backup does not help,
because the backup holds the same encrypted data and the key is not in
it. Workflows survive; the credentials inside them do not, and each one
has to be entered again by hand.

## Coming from n8n 1.x or 2.x

Version 3 is a breaking release. Read this before you point it at an
existing database.

- **Nodes were removed.** The Function, Function Item, Item Lists, Cron,
  Interval and Read PDF nodes are gone, along with the legacy OpenAI
  node and version 1 of the AI Agent node. Workflows that use them will
  not run until you rebuild those steps with the current nodes.
- **Run the Migration Report first.** On any 2.39 or later instance,
  open Settings, then Migration Report. It lists the workflows and
  settings the upgrade affects, so you can fix them while you are still
  on 2.x.
- **Version 1 support has an end date.** n8n ends support for 1.x on
  31 December 2026. Version 2 keeps security fixes for 12 months after
  3.0 stable ships. Staying put is an option with a deadline, not a
  permanent choice.
- **Back up before you move.** Take a database backup and save your
  current encryption key before upgrading an existing instance. This
  template is a fresh install; it does not migrate an existing database
  for you.

## What is not included

**Queue mode and workers are not in this template.** n8n runs in regular
mode: one process serves the editor and runs every execution.

That is a deliberate choice, not a missing feature. Regular mode is one
service to watch, one place logs go, and no Redis to run or pay for. It
is the right default for most self hosted instances, and it is the mode
where every n8n feature behaves the way the docs describe. If you
outgrow it, you will know from execution times, and moving to workers
later is a change to a working install, not a rescue of a broken one.

## Status

Current pin: **3.3.0**, a pre-release published 2026-11-17. It is pinned
for pre-launch testing of this template, so the 3.0 changes are
exercised now rather than discovered at launch. When n8n ships the
stable 3.x release, the pin moves to that tag, the template gets a fresh
live test, and only then is it published as n8n 3.

## Live verification

Run on Railway on 2026-11-23, pin 3.3.0, in a throwaway project that
was deleted after the test:

- Both services came online. The n8n logs showed the Postgres
  migrations running, then the editor reachable on port 5678.
- The owner account setup completed and landed in the editor.
- A webhook workflow (Webhook trigger into a Set node) was saved,
  published, and called at its production URL. It returned the exact
  marker JSON the Set node outputs.
- The n8n service alone was restarted. The owner account, the workflow
  in its published state, and the webhook response all survived.
- Memory at test time: about 739 MB for n8n, about 114 MB for Postgres.

The test also produced four spec fixes, all applied: no volume on the
n8n service (root owned mounts crash loop it), `N8N_LISTEN_ADDRESS`
set, `N8N_WEBHOOK_URL` in place of the deprecated `WEBHOOK_URL`, and
the deprecated runners variable dropped. The stable pin gets this same
test again before the template is published.

## Update policy

The version is pinned to an exact tag, in `N8N_VERSION` and in
`template.json`. It never floats. A bump is a deliberate change: update
both places, check the release notes for anything that touches the
database, the encryption key or execution behavior, run a live test
deploy, and republish only after the test passes.

## License

The template files in this repo are Apache-2.0. See
[LICENSE](LICENSE) and [NOTICE](NOTICE). n8n itself is a product of
n8n GmbH under the Sustainable Use License; this repo contains no n8n
code and only references the official public Docker image. This is a
community template; it is not made, endorsed or supported by n8n GmbH.
