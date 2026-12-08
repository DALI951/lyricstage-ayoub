# RULES — LyricStage (Ayoub edition)

Fork of `C:\Users\Dali\Projects\lyricstage` on branch `ayoub-solo`. Same stack (React/Vite client + Node server + Electron desktop + browser extension), **minus every account/cloud feature**.

## Edition contract (read first)

- `SOLO_EDITION = true` in `server/lib/config.js` and `client/src/lib/edition.js`. Never flip it back on this branch.
- Removed on purpose: account/Google sign-in, cloud DB, Google Drive backup, GitHub sync, phone pairing UI, `cloud/` PHP API.
- Blocked at the server: `/api/auth/*`, `/api/sync/db/*`, `/api/sync/cloud*`, `/api/sync/drive/*`. Returns 404 "Not available in this edition."
- Updater is disabled (`/api/update/check` always `hasUpdate:false`) — Ayoub gets builds manually.
- Only personal data allowed: the Gemini API key in `%APPDATA%\LyricStage\data\settings.json`.
- Do not reintroduce personal literals (Dali's email, `modali.powerpme.com`, `DALI951/lyricstage-sync`). `client/dist` is grepped for them before shipping.

## Commands (exact)

- Build UI: `npm run build` (repo root)
- Portable Windows exe: `npm run build:desktop:portable` → `dist-desktop\LyricStage-Portable-2.4.2.exe`
- Tests: `npm test` (expect 22 pass, 1 skipped — the OAuth test is skipped by design)
- Package for delivery: copy exe to `C:\Users\Dali\Documents\LyricStage-Ayoub\`, zip `extension\` → `lyricstage-extension.zip`, refresh `SHA256SUMS.txt`, zip the folder.

## Do nots

- Never commit `data/`, `dist/`, `dist-desktop/`, `node_modules/`, `*.jks`, `key.properties`.
- Never bump the version without updating `mobile/pubspec.yaml`, `extension/manifest.json` and the `client/index.html` title (test enforces it).

## Decisions

- 2026-12-08 — Edition created for Ayoub Adala: single PC, Gemini BYOK only, no backups/sync. Source `git archive`-clean, no secrets.
- 2026-12-08 — Settings modal sections deleted by line-range (account, cloud DB, Drive, GitHub sync, phone pairing). Cloud/Drive/sync handlers remain as dead code.
- 2026-12-08 — Portable exe only (no installer) so no admin rights are needed.
