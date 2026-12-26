# GrappA Guest Guide — Assistant Update Instructions

This repository is a pure static Progressive Web App (PWA) published directly from `main` with no build step.

## 1. Always Pull Before Editing
Before making any changes, run `git pull origin main` so edits made on other computers are not overwritten.

## 2. Updating the App & Service Worker
- Main app code lives in `index.html`, with local assets (images, PDFs, `gpx_data.js`, `.gpx` files) in the repository root.
- Whenever you change `index.html`, `manifest.json`, `gpx_data.js`, or any asset used by the app, open `service-worker.js` and:
  1. Increment `APP_CACHE` by 1 (for example, `grappa-guest-guide-v48` -> `grappa-guest-guide-v49`).
  2. Update the matching version number in `console.log('Service Worker: Caching App Shell (vXX)')`.
  3. Update `URLS_TO_CACHE` if any local pre-cached images, PDFs, or scripts were added, renamed, or removed.
- Leave `TILE_CACHE` (`grappa-map-tiles-v1`) unchanged so guests keep their cached offline map tiles.
- Docs-only edits (`AGENTS.md`, `README.md`) do not require bumping `APP_CACHE`.

## 3. Quality, Care & Verification Before Publishing
- Treat every edit as production-facing for real guests. Work carefully and thoroughly: inspect surrounding code before changing anything, keep edits cleanly scoped, and verify that both English and Hebrew (RTL) content, buttons, links, and mobile layouts remain intact.
- Run thorough checks before committing and pushing: validate JavaScript syntax in inline `<script>` blocks, check balanced HTML tags, verify every referenced local image/PDF/asset exists on disk and matches `URLS_TO_CACHE`, and review `git diff` line by line to catch unintended regressions.

## 4. Committing & Pushing
- Authentication, author identity, and credential settings are configured directly in `.git/config`. Never try to edit `.git/config`.
- Use standard Git commands from the repository root:

```powershell
git pull origin main
git add -A
git commit -m "Describe the update"
git push origin main
```
