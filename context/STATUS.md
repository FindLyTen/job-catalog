---
owner: Maxim
last_reviewed: 2026-12-05
applies_to: /root/projects/job-applyer/catalog
review_rule: 14d
---
# Job Catalog — status
Last verified: 2026-12-05 (VPS1), by AI. Server copy intact (899 sources, sha256 unchanged);
PUBLIC ACCESS BROKEN: Pages URL, raw data.json and github.com/FindLyTen all return 404 to anonymous users.

## Health (checked live 2026-12-05)
- Public access: `https://findlyten.github.io/job-catalog/catalog.html` -> HTTP 404 (also 404 on 2026-12-04).
  `raw.githubusercontent.com/FindLyTen/job-catalog/main/data.json` -> 404; `github.com/FindLyTen` -> 404;
  `gh api users/FindLyTen` -> 404. Via the logged-in `gh` the repo is still `public`, Pages status
  `built` (last build 2026-11-19, commit fa98e61). Most likely the FindLyTen account is hidden/flagged
  by GitHub (verify in GitHub settings/support). Consumers of the raw URL (`clients_parser`) get 404.
- Remote `main` HEAD = `fa98e61` (2026-11-19, 4 banner/README commits after 3baa218).
  Branch `server-backup` updated 2026-12-05 02:04 UTC by the nightly backup.
- Server copy: `/root/projects/job-applyer/catalog`, git HEAD `3baa218` (behind remote main by 4 commits);
  only untracked file `opencode.json`. Old `/root/job-catalog` path and symlink removed 2026-12-04.
- `data.json`: 899 sources, 18 categories, sha256 `65649f66c797746593c19dce19852145c70ed22d02b40c104cada0c75e8f6598` (unchanged).
- `job-catalog.service`: disabled + inactive (owner's decision 2026-10-28). Nothing on :5056, no nginx site.
- Old path `/var/www/job_catalog`: absent.
- Rebuild views: `cd /root/projects/job-applyer/catalog && python3 tools/build_views.py` (Python 3 only).
- Server access: Tailscale only; `jobcatalog-pc-key` not in `/root/.ssh/authorized_keys` (verified).
- Deploy key `/root/.ssh/job_catalog_ed25519` present (remote alias `github-job-catalog`).
- Backups: `/opt/vps-agent/CLAUDE.md.bak-20261028` present; `/root/job-catalog.bak-20261028` moved to
  `/root/_trash-20261204/` in the 2026-12-04 cleanup. Mirrored via `/backup/github/projects.conf` row `job-catalog`.
- No secrets or personal data in the public repo.
