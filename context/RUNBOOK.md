# Runbook — job-catalog

## Where things live
- PC project: `F:\job_catalog` (work files in `_work\`, reports in `reports\`, tools in `tools\`).
- Server VPS1: Tailscale `100.97.181.59`, folder `/root/projects/job-applyer/catalog`.
- Public page: https://findlyten.github.io/job-catalog/catalog.html (404 on 2026-12-04 and 2026-12-05 — see STATUS)

## Check the public page
1. Open the URL above.
2. Expect the counter "899 of 899 shown" and 18 category cards.
3. Search (e.g. "himalayas" -> 1 result) and filters (category AI & Data -> 32,
   country Germany -> 38, region Europe -> 195) must work. Verified 2026-10-30.
4. Quick server-side check: `curl -sI <URL> | head -1` must say 200 (was 404 on 2026-12-05).

## Change the catalog (additive only)
1. Edit `data.json` (append items; never rename or remove fields).
2. Run `python tools\build_views.py` from `F:\job_catalog`.
3. Commit `data.json` plus all regenerated files together, one logical change per commit.
4. Do not force-push, do not rewrite history.

## Move files PC -> VPS1
1. No SSH, no new keys. Use Taildrop:
   `"C:\Program Files\Tailscale\tailscale.exe" file cp <file> 100.97.181.59`
2. Files land in the server's Taildrop inbox; the VPS1 terminal session moves them
   into place. The VPS1 terminal does not build anything.

## Pack handoff
1. Put context files into `_pack\context\`.
2. Pack: `tar -czf jobcatalog-pack-YYYYMMDD.tar.gz _pack` (Windows tar.exe works).
3. Write the SHA-256 into `jobcatalog-pack-YYYYMMDD.sha256`.
4. Taildrop both files to VPS1.

## Never do
- Never log in to VPS1 over SSH, never recreate keys.
- Never push to GitHub from this PC.
- Never read, print or copy secrets, tokens, keys.
- Never delete anything without the owner's explicit yes.
