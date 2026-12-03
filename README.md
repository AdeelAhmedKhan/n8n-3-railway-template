# n8n 3 on Railway

Railway template for n8n 3 on the floating stable tag
(`n8nio/n8n:stable`, resolved version recorded in `N8N_VERSION`,
currently 3.4.3), the workflow automation platform from n8n GmbH.
New deploys always get the newest stable release, and the current
version is stated up front, here and on the template page.

n8n 3 went stable on 1 December 2026. This template floats the
stable tag (Ahmed's call, 2026-12-02), so it serves 3.4.3 today and
picks up new stable releases as they ship. The daily version watch
checks Docker Hub tag digests and retests each new stable release;
when a future major takes the stable tag, that move needs a re-pin
decision before redeploys upgrade anyone across majors.

The deployer guide is [TEMPLATE_OVERVIEW.md](TEMPLATE_OVERVIEW.md). The
template definition is [template.json](template.json).

## What you get

Two services:

- **n8n**: the official image, `n8nio/n8n` on the stable tag, serving
  the editor and the API on port 5678. It carries a persistent volume
  on its data directory (`/home/node/.n8n`): binary files and community
  nodes survive redeploys, and only one copy of n8n runs at a time
  during a redeploy, so schedule triggers do not fire twice. Railway
  mounts volumes root owned while n8n runs as the node user, so the
  service starts as root only long enough to fix the volume ownership,
  then drops to the node user before n8n starts. A readiness
  healthcheck (`/healthz/readiness`, 600 second timeout) gates every
  deploy, so a deploy reports healthy only when n8n is actually ready.
- **Postgres**: Railway's Postgres 18 image. Workflows, credentials and
  execution history live here, on their own volume.

n8n can run on its built in SQLite database. This template uses Postgres
instead, because Postgres is what n8n itself recommends once an instance
holds real workflows, and because execution history grows fast.

## Features

What n8n itself gives you, on this install:

- **Visual workflows.** Build automations in a drag and drop editor:
  triggers, logic, apps and AI steps as nodes on a canvas. No code
  needed to start, and a Code node is there when you need it.
- **400+ built in integrations.** Slack, Gmail, Google Sheets, HubSpot,
  Postgres, OpenAI and hundreds more, with credentials stored encrypted
  in your own database.
- **AI agents.** The current AI Agent node (Tools Agent) connects a
  language model to tools, memory and vector stores, so you can build
  agents that act instead of only answering.
- **Triggers for everything.** Webhooks, schedules, manual runs, and
  events from the apps you connect, including chat triggers for Slack
  and Telegram.
- **Code when you need it.** JavaScript runs in a separate runner
  process by default in version 3. Python Code nodes need Python in
  the image, which the official image does not carry, so treat Python
  as unsupported here.
- **Your data stays yours.** Workflows, credentials and run history
  live in your Postgres on Railway. There is no per workflow fee and
  no vendor cloud holding your data.
- **Run history and versioning.** Every execution is recorded, so you
  can inspect what ran and what failed, and roll a workflow back to
  an earlier version.

What version 3 changes:

- **Docker only.** Self hosted n8n runs in Docker from 3.0 on; npm
  installs are gone. This template already deploys the Docker image,
  so nothing changes for you.
- **Cleaner, stricter defaults.** Unverified community nodes are off
  unless you allow them, Code node tasks time out at 60 seconds
  instead of 300, and Slack credentials need a signing secret.
- **New features land here only.** n8n ships new features on 3.x from
  here on. Version 2 gets security and critical fixes for 12 months
  from December 2026, and 1.x ends 31 December 2026.

## The defaults, and why

- **Encryption key generated at deploy.** n8n stores the credentials you
  give it (API keys, OAuth tokens) encrypted with `N8N_ENCRYPTION_KEY`.
  The template generates a random key at deploy time. Read the warning
  below before you do anything else.
- **Public address wired for you.** `N8N_HOST`, `N8N_PROTOCOL` and
  `N8N_WEBHOOK_URL` point at your Railway domain, so webhooks and OAuth
  callbacks work from the first boot with nothing to edit. If you attach
  a custom domain later, update all three.
- **Proxy and cookie settings set for Railway.** `N8N_PROXY_HOPS=1`
  and `N8N_SECURE_COOKIE=true` match the single HTTPS proxy Railway puts
  in front of the app.
- **No listen address set, on purpose.** n8n binds `::` (dual stack)
  by default. Setting `N8N_LISTEN_ADDRESS=0.0.0.0` binds IPv4 only,
  and Railway's deploy healthcheck then never reaches the app: the
  deploy fails its healthcheck although n8n is ready in seconds and
  the public URL works. That cost two failed retests before the bind
  was identified as the cause (2026-12-03). The readiness healthcheck
  runs with a 600 second timeout (`RAILWAY_HEALTHCHECK_TIMEOUT_SEC`).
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
  31 December 2026. Version 2 keeps security fixes for 12 months from
  December 2026, when 3.0 went stable. Staying put is an option with
  a deadline, not a permanent choice.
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

Current version: **3.4.3** via the floating stable tag. n8n 3 went
stable on 2026-12-01 (3.4.1); 3.4.2 followed on 2026-12-02 with a
single core fix, and the stable tag moved to 3.4.3 on 2026-12-03.
The template was published 2026-11-30 on a 3.4.1 digest pin and
moved to the stable float on 2026-12-02. The 3.5.x line is
pre-release and is not used here. On 2026-12-03 the template gained
the persistent volume and the readiness healthcheck described above,
both live tested the same day.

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
the deprecated runners variable dropped.

Run on Railway on 2026-11-28, pin 3.4.1, in a throwaway project that
was deleted after the test:

- Both services came online. The n8n logs showed "Version: 3.4.1" and
  "n8n ready on 0.0.0.0, port 5678".
- The owner account setup completed and landed in the editor.
- A webhook workflow (Webhook trigger into a Set node) was saved,
  published, and called at its production URL. It returned exactly
  {"proof":"n8n-34-ok"}. The webhook node's Respond setting had to be
  "When Last Node Finishes", not the "Immediately" default.
- The n8n service alone was restarted. The owner account, the workflow
  in its published state, and the webhook response all survived.
- Memory at test time: not visible, the Metrics page showed no data.

Run on Railway on 2026-11-30, pin 3.4.1, from the PUBLISHED template
page (https://railway.com/deploy/n8n-3-1), in a throwaway project that
was deleted after the test:

- Both services came online. The n8n logs showed "Version: 3.4.1" and
  "n8n ready on 0.0.0.0, port 5678". The deployed image was the exact
  digest pin, and no healthcheck was set.
- The owner account setup completed and landed in the editor.
- A webhook workflow (Webhook trigger into a Set node) was saved,
  published, and called at its production URL. It returned exactly
  {"proof":"n8n-3-pub-ok"}, before and after an n8n-only restart.
- Memory at test time: about 530 MB for n8n, CPU about 0.25 vCPU.

Run on Railway on 2026-12-02, floating tag `n8nio/n8n:stable`,
resolved to **3.4.2**, from the PUBLISHED template page
(https://railway.com/deploy/n8n-3-1), project
test-n8n3-fix-20261202, kept running as the rate project:

- Both services came online. The n8n logs showed "Version: 3.4.2"
  and "n8n ready on 0.0.0.0, port 5678". The deployed image was the
  floating stable tag, and no healthcheck was set.
- The owner account setup completed and landed in the editor.
- A webhook workflow (Webhook trigger into a Set node, Respond set
  to "When Last Node Finishes") returned exactly
  {"proof":"n8n-3-stable-ok"}, before and after an n8n-only restart.
- Memory at test time: about 566 MB for n8n.

Run on Railway on 2026-12-03, floating tag resolved to **3.4.3**,
from the PUBLISHED template page, after the volume and healthcheck
upgrade (test projects deleted after, except the volume test project
kept as a running fleet instance):

- Volume upgrade: fresh deploy with the `/home/node/.n8n` volume,
  owner setup, webhook proof {"proof":"fleet-ok"} before and after
  an n8n-only restart, and the Tavily community node
  (@tavily/n8n-nodes-tavily) still installed after the restart,
  proving volume persistence.
- Healthcheck: with `N8N_LISTEN_ADDRESS=0.0.0.0` set, the readiness
  healthcheck failed although the app was ready in 17 seconds and
  the endpoint answered ok through the public URL. With the bind
  dropped (logs: "n8n ready on ::, port 5678"), the healthcheck
  passed, the deploy went online in about 75 seconds with no 502,
  and the webhook proof held across a restart and a redeploy.

## Update policy

The template floats the stable tag, so there is no pin to bump
inside the 3.x line: new deploys pick up each stable release as it
ships. The version watch checks Docker Hub tag digests daily; when
the stable tag moves, run a live test deploy, record the new
resolved version in `N8N_VERSION` and the docs, and check the
release notes for anything that touches the database, the
encryption key or execution behavior. When a future major takes
the stable tag, stop and decide: re-pin to the 3.x line or
re-scope the template, before redeploys upgrade anyone across
majors. Never use `beta` or `next` here.

## License

The template files in this repo are Apache-2.0. See
[LICENSE](LICENSE) and [NOTICE](NOTICE). n8n itself is a product of
n8n GmbH under the Sustainable Use License; this repo contains no n8n
code and only references the official public Docker image. This is a
community template; it is not made, endorsed or supported by n8n GmbH.
