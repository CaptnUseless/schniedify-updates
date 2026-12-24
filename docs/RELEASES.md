# SchniediFy Releases

Release-Historie für dieses Repo (APK + `latest.json`). Verfahren: siehe
`UPDATE-VERFAHREN.md`. **Keine APK ohne Freigabe von Simon veröffentlichen.**

## v1.19.0 — 2026-12-24 (Release über dieses Repo, Freigabe Simon per Telegram)
- `latest.json` + `releases/SchniedyFy-v1.19.0-debug.apk` (SHA-256 in
  latest.json gepflegt; versionCode 28, versionName 1.19.0 per aapt2 verifiziert).
- Quellstand: Tag `v1.19.0` im Privatrepo `schniedyfy` (Commit 5fff729).
- Inhalt gegenüber v1.18.0: UX-Optimierungen — 2-zeilige Titel in allen
  Songlisten, Lauter/Leiser-Regler im Vollbild-Player (persistiert), neu
  eingefügte Songs ganz oben in Playlists/Favoriten, „Das könnte dir
  gefallen“ (Mix aus Favoriten, eigener Tab + ersetzt den leeren Suche-Zustand).

## v1.18.0 — 2026-12-23 (ERSTES Release über dieses Repo)
- Repo auf Simons Freigabe öffentlich geschaltet (2026-12-23); Historie vorher
  auf Secrets geprüft (nur Doku-Dateien).
- `latest.json` + `releases/SchniediFy-v1.18.0-debug.apk` (SHA-256 in
  latest.json gepflegt).
- **End-to-End am Redmi verifiziert (2026-12-23):** v1.17.0 → Update erkannt
  (Datum/Größe/Notes) → Download mit Fortschritt + SHA-256-Prüfung →
  „Jetzt installieren" → MIUI-Berechtigung + Play-Protect-Scan →
  System-Installer → v1.18.0/vc27 installiert → „✓ v1.18.0 ist aktuell."
- Inhalt gegenüber v1.17.0: nur Versions-Bump (Feature-Release war v1.17.0).

## v1.17.0 — 2026-12-23 (nur Testgerät/Simon-Direktversand, nicht hier veröffentlicht)
- In-App-Update: Einstellungen → UPDATE — Auto-Check der `latest.json`,
  Statusanzeige, „Update herunterladen" (Fortschritt + SHA-256-Prüfung),
  „Jetzt installieren" (System-Installer; `REQUEST_INSTALL_PACKAGES`).
- `UpdateStore.kt`, `file_paths.xml` (FileProvider `cacheDir/update/`).
- Debug-Build; Signatur muss zu allen späteren Updates passen (Debug-key).