# Centivo — Sales/Renewal Project Plan

Live status page: `index.html`. Self-contained (no build step, no dependencies) — GitHub Pages serves it directly.

## Updating

1. Edit `index.html` (check/uncheck items, adjust dates, etc.).
2. `git add index.html && git commit -m "update status"`
3. `git push`

GitHub Pages rebuilds automatically within about a minute of a push to `main`.

## Notes

- Checkbox state is stored in each visitor's browser (localStorage), not shared — Louis's local copy is the source of truth. Re-commit after check-ins so the published page reflects current status.
- No member-level or PHI data belongs in this repo or page — it's a scope/timeline planning document only.
