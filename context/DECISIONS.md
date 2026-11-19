# Decisions — job-catalog (owner: Maxim, 2026-10-24..29)

- Redesign the catalog to be beautiful, categorised, human- and machine-readable.
- Editing happens on the PC in ZCode; files move to the server by Taildrop.
- The `data.json` structure stays unchanged; additive changes only.
- The old tool warehouse `van7_sklad` stays retired; `van7_storage` was used only
  as a model, not as a dependency.
- Of 136 old-only sources: 20 added after a link check; 76 dead, 26 unchecked and
  13 same-name were left out.
- Personal data was removed from `app/api.py` (current version). What to do about the
  old text in the public GitHub history is still the owner's decision.
- The temporary SSH key was removed; SSH access PC -> VPS1 stays closed on purpose.
- The GitHub account is only FindLyTen.
- 2026-10-29 work split: ZCode builds on the PC; the VPS1 terminal only places files,
  writes the task board, and does read-only server checks (to save server tokens).
- 2026-10-28 GitHub Pages enabled for the public catalog page.
- Deletions on the PC always need the owner's explicit yes first.
- 2026-10-29: ZCode builds, VPS1 terminal only places files, board and read-only checks.
