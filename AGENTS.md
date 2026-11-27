# Rules for this repo

- **Never commit a real secret.** No real `N8N_ENCRYPTION_KEY`, Postgres
  password, or any other credential in any file, including tests,
  examples and the compose test file. Values in `template.json` are
  `secret()` expressions or references to them; test files use obvious
  placeholder values only. Run a secret scan before every push.
- **Pinned upstream image only.** The n8n service references the official
  image `docker.n8n.io/n8nio/n8n` at the exact tag in `N8N_VERSION`.
  Never float to `latest` or any moving tag. This repo ships no n8n
  code; it only references the official public image.
- **No push, publish or deploy from this repo.** Pushing to GitHub,
  publishing or updating the Railway template, and test deployments are
  separate, human-approved steps. Build and validate locally only.
- **Honesty in docs.** Until the launch swap, state plainly that the pin
  is a pre-release used for testing; after the swap, state the stable
  tag. State regular-mode-only plainly: no queue mode, no workers.
  Never claim a live verification that has not run.
