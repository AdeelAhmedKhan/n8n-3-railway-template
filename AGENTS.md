# Rules for this repo

- **Never commit a real secret.** No real `N8N_ENCRYPTION_KEY`, Postgres
  password, or any other credential in any file, including tests,
  examples and the compose test file. Values in `template.json` are
  `secret()` expressions or references to them; test files use obvious
  placeholder values only. Run a secret scan before every push.
- **Floating stable tag only.** The n8n service references the
  official image `n8nio/n8n:stable` on Docker Hub (Docker Hub, not
  docker.n8n.io: Railway's validator rejected that registry at
  service creation in the 2026-11-23 test; same official image, same
  digest). Ahmed's call 2026-12-02: float stable so new deploys
  always get the newest stable release (3.4.2 on 2026-12-02).
  Never use `beta` or `next` (pre-releases, 3.5.1 on 2026-12-02).
  `N8N_VERSION` records the version the stable tag resolved to on
  the last live test, verified against Docker Hub at test time.
  The version watch checks Docker Hub tag digests daily; when the
  stable tag moves inside 3.x, retest and record the new resolved
  version. When a future major takes the stable tag, a re-pin
  decision is required before redeploys upgrade anyone across
  majors. This repo ships no n8n code; it only references the
  official public image.
- **No push, publish or deploy from this repo.** Pushing to GitHub,
  publishing or updating the Railway template, and test deployments are
  separate, human-approved steps. Build and validate locally only.
- **Honesty in docs.** State plainly that the template floats the
  stable tag (3.4.2 on 2026-12-02, stable since 2026-12-01), that
  a redeploy after a new stable release upgrades to it, and that
  3.5.x is pre-release and not used here. State regular-mode-only
  plainly: no queue mode, no workers. Never claim a live
  verification that has not run.
- **Healthcheck `/healthz/readiness` ships, and the bind is the
  whole story (settled 2026-12-03 on 3.4.3).**
  With `N8N_LISTEN_ADDRESS=0.0.0.0` (IPv4 only) Railway's deploy
  healthcheck never passes though the app is ready in 17s (proven
  2026-11-27 on 3.3.0, again 2026-12-03 on 3.4.3). With NO listen
  address set, n8n binds `::` (dual stack) and the healthcheck
  passes (online in ~75s, webhook proof across restart and redeploy,
  no gateway 502; the 502 that motivated the 0.0.0.0 bind on 3.3.0
  did not recur on 3.4.3). Never set `N8N_LISTEN_ADDRESS` on this
  template. Timeout 600 rides `RAILWAY_HEALTHCHECK_TIMEOUT_SEC`
  (the Composer has no timeout field). Any future healthcheck or
  bind change needs a passing live deploy before it ships.
- **Volume on /home/node/.n8n requires the chown start command.**
  Railway volumes are root-owned; a bare volume crash-loops n8n
  (proven 2026-11-23). The working pattern (live-tested 2026-12-03):
  `RAILWAY_RUN_UID=0` plus start command
  `/bin/sh -c 'chown -R node:node /home/node/.n8n 2>/dev/null; export HOME=/home/node; exec su -p -s /bin/sh node -c "exec /sbin/tini -- /docker-entrypoint.sh"'`.
  The `/bin/sh -c` wrapper is mandatory: Railway exec-prepends start
  commands, so a multi-segment command runs only its first segment
  and exits 0 silently (proven 2026-12-03).
