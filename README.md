# vm-heartbeat-monitor

External dead man's switch for Shiro's VM.
- The VM force-pushes a single-commit `heartbeat` branch every ~10 minutes
  using a repo-scoped deploy key (write access to this repo only).
- GitHub Actions checks every 30 minutes; if the heartbeat is older than
  45 minutes it opens an issue and notifies Discord (webhook secret
  `DISCORD_WEBHOOK_URL`), and closes/notifies on recovery.
