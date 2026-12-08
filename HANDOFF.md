# HANDOFF — LyricStage (Ayoub edition)

_Updated 2026-12-08_

## State

- **Done and shipped to disk:** portable build `dist-desktop\LyricStage-Portable-2.4.2.exe`, packaged for delivery in `C:\Users\Dali\Documents\LyricStage-Ayoub\` (exe + `lyricstage-extension.zip` + `README.txt` + `SHA256SUMS.txt`) and zipped as `C:\Users\Dali\Documents\LyricStage-Ayoub-2.4.2.zip` (126 MB).
- Verified live: packaged Electron app boots (isolated `--user-data-dir`), serves the UI on its embedded server, `/api/auth/status` → 404, `/api/update/check` → `hasUpdate:false`, fresh profile `hasApiKey:false`.
- `npm test`: 22 pass, 1 skipped (OAuth test skipped by design). Build green.
- Branch `ayoub-solo` in `C:\Users\Dali\Projects\lyricstage-ayoub`; `main` (Dali's own edition) untouched.

## Next

- Send the zip to Ayoub (WhatsApp/Drive — 126 MB) or hand over the folder.
- Optional: build the NSIS installer variant (`npm run build:desktop`) if he wants Start-menu shortcuts.
- Optional: APK variant for his phone — needs Flutter SDK or a CI runner; currently **not** included.
- If Ayoub reports anything, make changes here, rebuild, and re-send manually (no auto-updater).

## Blocked

- Nothing.

## Watch-outs

- Single-instance lock means you cannot run this build while Dali's own LyricStage is running; use `--user-data-dir=<temp>` for smoke tests.
- The portable exe is unsigned → SmartScreen "unknown publisher".
- Settings handlers for cloud/Drive/sync still exist as dead code inside `SettingsModal.jsx`; the UI sections are gone.
