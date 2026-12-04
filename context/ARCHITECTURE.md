# Architecture — job-catalog

## What it is
A public catalog of 899 job-search sources in 18 categories, readable by humans and by
machines (AI agents). Focus: Moldova / EU market, entry to middle level. Everything is public.

## Repository
- GitHub: `FindLyTen/job-catalog`, branch `main`, HEAD `3baa218` (verified live 2026-10-30).
- GitHub Pages (enabled 2026-10-29): https://findlyten.github.io/job-catalog/catalog.html
- Raw data for consumers: https://raw.githubusercontent.com/FindLyTen/job-catalog/main/data.json

## Key files (repo root)
- `data.json` — source of truth: `{ "cats": [...], "items": [...] }`; 899 items, 18 cats.
  Structure is frozen: additive changes only, no renamed or removed fields.
- `catalog.html` — human-facing offline page (search + filters), all data embedded.
- `INDEX.md`, `mindmap.md`, `mindmap.html` — human-readable views.
- `index.json`, `index.jsonl`, `schema.json` — machine-readable views.
- `tools/build_views.py` — regenerates all views from data.json and validates them.
- `app/api.py` — optional small Flask app serving the catalog; personal data removed
  from the current version (old commits still show it in GitHub history — decision pending).
- `vendor/mermaid.min.js` — the only third-party file (MIT), makes the mind map work offline.

## How it is built and published
- Builds run on the PC: `python tools/build_views.py` in `F:\job_catalog`.
- `data.json` must stay byte-identical when only views are rebuilt.
- Publishing = commit to GitHub `main`. Direct push from this PC is currently not
  possible and must not be attempted. (verify: how commits are published now)

## Server copy (VPS1)
- Tailscale IP 100.97.181.59, folder `/root/projects/job-applyer/catalog`, synced to `3baa218` on 2026-10-28.
- `job-catalog.service` exists but is OFF (disabled 2026-10-28); not in the server backup list.
- No SSH from the PC (removed on purpose 2026-10-28). File transport = Taildrop only.
- Server-side work is limited to: placing files, task board, read-only checks.

## Rules
- One GitHub account: FindLyTen. No other accounts.
- Never commit secrets, tokens, keys, `.env`, backups or `_work/` — the repo is public.
- Old tool warehouse `van7_sklad` stays retired; `van7_storage` was only a model.
