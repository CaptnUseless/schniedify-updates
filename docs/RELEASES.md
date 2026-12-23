# SchniediFy Releases

Release-Historie für dieses Repo (APK + `latest.json`). Verfahren: siehe
`UPDATE-VERFAHREN.md`. **Keine APK ohne Freigabe von Simon veröffentlichen.**

## v1.18.0 — ausstehend
- Erster Release über dieses Repo (`latest.json` + APK) — wartet auf die
  Entscheidung zum Repo-Zugang (öffentlich / Token / eigener Server).
- Zweck: End-to-End-Test des In-App-Updates (Gerät hat v1.17.0 → muss das
  Update erkennen, laden (SHA-256) und installieren).

## v1.17.0 — 2026-12-23 (nur Testgerät/Simon-Direktversand, nicht hier veröffentlicht)
- In-App-Update: Einstellungen → UPDATE — Auto-Check der `latest.json`,
  Statusanzeige, „Update herunterladen" (Fortschritt + SHA-256-Prüfung),
  „Jetzt installieren" (System-Installer; `REQUEST_INSTALL_PACKAGES`).
- `UpdateStore.kt`, `file_paths.xml` (FileProvider `cacheDir/update/`).
- Debug-Build; Signatur muss zu allen späteren Updates passen (Debug-key).