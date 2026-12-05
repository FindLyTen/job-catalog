# Changelog — job-catalog

## 2026-10-30 (PC session)
- Checked the public Pages URL from the PC: loads, counter "899 of 899 shown",
  search and category/country/region filters verified working (AI & Data -> 32,
  Germany -> 38, Europe -> 195; "himalayas" -> 1).
- GitHub `main` HEAD re-checked: still `3baa218` ("Add 20 verified sources, 879 -> 899").
- `data.json` SHA-256 re-verified: `65649f66...f6598` (899 items, 18 cats).
- Wrote the project-pack context files: TASKS.md, ARCHITECTURE.md, RUNBOOK.md,
  DECISIONS.md, CHANGELOG.md (this folder).
- Built `jobcatalog-pack-20261029.tar.gz` + SHA-256 file. (sent to VPS1 via Taildrop)
- Tidy: junk list produced; deletions only after the owner's yes.
- VPS1 window (2026-10-30): pack jobcatalog-pack-20261029 placed + SHA-256 verified, context pack copied into context/, STATUS.md verified to 2026-10-30, task-board issues #68-75 created, read-only SSH/firewall/fail2ban/listing checks done, deleted /root/jobcat_discovery/ (orphan export, freed ~1.5 MB).

## 2026-10-29
- Work split agreed: builds on the PC; the VPS1 terminal only places files, keeps
  the task board, and does read-only server checks.

## 2026-10-28
- GitHub Pages enabled by the owner.
- Catalog redesigned and published: catalog.html, INDEX.md, mindmap, index.json,
  index.jsonl, schema.json, tools/build_views.py.
- 20 of 136 old-only sources restored after a link check; 76 dead, 26 unchecked,
  13 same-name left out.
- Personal data removed from app/api.py.
- Server copy /root/projects/job-applyer/catalog synced to commit 3baa218.
- Temporary SSH key removed; SSH access PC -> VPS1 closed on purpose.
- job-catalog.service disabled and stopped (owner's decision).

## 2026-12-05 (VPS1 context refresh, by AI)
- Read-only re-check: Pages URL, raw data.json and github.com/FindLyTen all 404 anonymously (account looks hidden/flagged); remote main now fa98e61, server copy still 3baa218; data.json unchanged; service still off; backup dir moved to /root/_trash-20261204. STATUS/ARCHITECTURE/RUNBOOK updated.
