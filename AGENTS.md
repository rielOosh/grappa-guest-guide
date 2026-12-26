# GrappA Guest Guide — Assistant Update Instructions

This repository is a pure static Progressive Web App (PWA) published directly from `main` with no build step.

## 1. Always Pull Before Editing
Before making any changes, pull the latest commits from `origin/main` so edits made on other computers are not overwritten.

## 2. Updating the App & Service Worker
- Main app code lives in `index.html`, with local assets (images, PDFs, `gpx_data.js`, `.gpx` files) in the repository root.
- Whenever you change `index.html`, `manifest.json`, `gpx_data.js`, or any asset used by the app, open `service-worker.js` and:
  1. Increment `APP_CACHE` by 1 (for example, `grappa-guest-guide-v48` -> `grappa-guest-guide-v49`).
  2. Update the matching version number in `console.log('Service Worker: Caching App Shell (vXX)')`.
  3. Update `URLS_TO_CACHE` if any local pre-cached images, PDFs, or scripts were added, renamed, or removed.
- Leave `TILE_CACHE` (`grappa-map-tiles-v1`) unchanged so guests keep their cached offline map tiles.
- Docs-only edits (`AGENTS.md`, `README.md`) do not require bumping `APP_CACHE`.

## 3. Committing & Pushing with the Repo Token (Windows)
- Store the repo-scoped GitHub fine-grained Personal Access Token outside this repository at `..\.grappa-token` (the parent directory of the repo) or `%USERPROFILE%\.grappa-token`—never commit the token inside the repo.
- Inside sandboxed Windows shells where Git's default credential helpers fail on `sh.exe`, bypass `credential.helper` and pass the token through `http.extraheader` in PowerShell:

```powershell
$tokPath = if (Test-Path "..\.grappa-token") { "..\.grappa-token" } else { "$env:USERPROFILE\.grappa-token" }
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("x-access-token:" + (Get-Content $tokPath -Raw).Trim()))
git -c credential.helper= -c "http.extraheader=Authorization: Basic $b64" pull origin main
git add -A
git -c user.name="GrappA Editor" -c user.email="grappa-editor@users.noreply.github.com" commit -m "Describe the update"
git -c credential.helper= -c "http.extraheader=Authorization: Basic $b64" push origin main
```
