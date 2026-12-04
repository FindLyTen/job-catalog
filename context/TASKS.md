# Task board — job-catalog

## In progress
- 2026-10-30 PC tidy pass: junk list produced, deletions wait for the owner's yes.

## Open
- 2026-10-30 p1 review of SSH exposure on VPS1 (root password login seems enabled; read-only first). (verify) — claimed 2026-10-29 (VPS1 window), GitHub issue FindLyTen/tasks #68
- 2026-10-30 p2 forgotten GitHub token in an old document inside
  `/backup/job_catalog_final_20261012.tar.gz` (inventory who uses it, rotate, only then revoke;
  never revoke first). (verify)
- 2026-10-30 p2 decide whether the server page (job-catalog.service, Tailscale-only) is still wanted.
- 2026-10-30 p3 recheck the 26 unchecked old-only sources.
- 2026-10-30 p3 decide about the 13 same-name old-only sources.
- 2026-10-30 p3 tidy passes on the PC and the server.

## Blocked on Maxim
- 2026-10-30 confirm the GitHub Pages check done from the PC (result: page loads, counter
  "899 of 899 shown", search and category/country/region filters work).
- 2026-10-30 decide what to do about the old personal text that stays visible in the public
  GitHub history of `app/api.py` (rewriting history is risky; he decides).

## Done
- 2026-10-28 catalog redesigned and published: catalog.html, INDEX.md, mindmap, index.json,
  index.jsonl, schema.json, tools/build_views.py.
- 2026-10-28 20 of 136 old-only sources restored after a link check; 76 dead, 26 unchecked,
  13 same-name left out.
- 2026-10-28 personal data removed from app/api.py (current version).
- 2026-10-28 server copy /root/projects/job-applyer/catalog synced to commit 3baa218.
- 2026-10-28 temporary SSH key removed; SSH access PC -> VPS1 closed on purpose.
- 2026-10-29 GitHub Pages enabled (page verified live from the PC on 2026-10-30).
- 2026-10-29 work split agreed: ZCode builds on the PC; the VPS1 terminal only places files,
  writes the task board, and does read-only server checks (to save server tokens).
