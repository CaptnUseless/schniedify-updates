# SchniediFy Releases

Release-Historie für dieses Repo (APK + `latest.json`). Verfahren: siehe
`UPDATE-VERFAHREN.md`. **Keine APK ohne Freigabe von Simon veröffentlichen.**

## v1.20.0 — 2026-12-24 (Release über dieses Repo, Freigabe Simon per Telegram)
- `latest.json` + `releases/SchniediFy-v1.20.0-debug.apk` (SHA-256 `bfeebc1cc74ebf97ce86139a14912b596e7aa475ec724f2ee694f06f8f64e5a9`; versionCode 29, versionName 1.20.0 per `aapt2 dump badging` verifiziert).
- Inhalt gegenüber v1.19.0: **Update-Badge am Zahnrad** — kleines grünes „i“ (KamonGreen) oben rechts im Zahnrad-Icon in der Top-Bar, sobald ein Update verfügbar ist (States Available/Downloading/ReadyToInstall); der Update-Check läuft dadurch schon beim App-Start und nicht mehr erst beim Öffnen der Einstellungen.
- Quelle: Tag `v1.20.0` im Repo `CaptnUseless/schniedify`.
- Am Redmi (Testgerät Nr. 2) verifiziert: Badge wird bei verfügbarem Update (testweise vc30-Eintrag) korrekt oben rechts am Zahnrad gerendert (Pixel-Prüfung: KamonGreen #1DB954), Zahnrad-Tap öffnet unverändert die Einstellungen, UPDATE-Sektion zeigt das Update; bei Stand „up to date“ kein Badge.
- Prozedur wie bei v1.18.0/v1.19.0: debug-key signiert, manueller Installations-Flow über die App.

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