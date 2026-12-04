# Job Catalog — status

Last verified: 2026-10-30

- Delivery: public repo `FindLyTen/job-catalog`, branch `main`, commit `3baa218`.
- Server copy: `/root/projects/job-applyer/catalog` (clone of that repo, synced 2026-10-28).
- Old path `/var/www/job_catalog` was removed on 2026-10-12 and is not used.
- `job-catalog.service`: disabled and inactive (by owner's decision, 2026-10-28). No nginx site, nothing listens on :5056.
- `data.json`: 899 sources, 18 categories (was 879; +20 verified old sources on 2026-10-28).
  sha256 `65649f66c797746593c19dce19852145c70ed22d02b40c104cada0c75e8f6598`.
- Generated views: `catalog.html`, `INDEX.md`, `mindmap.md`/`mindmap.html`, `index.json`, `index.jsonl`, `schema.json`.
  Rebuild: `cd /root/projects/job-applyer/catalog && python3 tools/build_views.py` (needs only Python 3).
- Consumers: `clients_parser` reads the raw GitHub `data.json` (items: id, url, tags, sub, name) — unchanged fields.
- Server access: Tailscale only. Temporary PC key `jobcatalog-pc-key` removed from
  `/root/.ssh/authorized_keys` on 2026-10-28; backup of that file: `authorized_keys.bak-20261028`.
- Backups: `/root/job-catalog.bak-20261028`, `/opt/vps-agent/CLAUDE.md.bak-20261028`.
- GitHub deploy key on this server (`/root/.ssh/job_catalog_ed25519`) is unchanged and stays.
- No secrets or personal data in the public repo.
