# SchniediFy Releases

## v2.1.7 — 2027-01-01 (Release über dieses Repo, Freigabe Simon)
- `latest.json` + `releases/SchniediFy-v2.1.7-debug.apk` (versionCode 57, versionName 2.1.7 per `aapt2 dump badging` verifiziert; SHA-256 `27b50885080590fcefcdb4fc415cd32db88e14790a74e0226a066c27f398f742`, 27772028 Bytes).
- Inhalt gegenüber v2.1.6: **Designfarben im Menü** — Einstellungen → „Erscheinungsbild“: Hintergrund, Schrift und Akzent per Preset oder Hex-Wert (#RRGGBB), Live-Vorschau, Standardfarben wiederherstellen. Hintergrund und Schrift dürfen nicht gleich/zu ähnlich sein: Kontrast-Prüfung in `SettingsStore` (gleiche RGB-Farbe oder Kontrast < 1,8 wird abgelehnt), dynamisches ColorScheme in `Theme.kt`, persistiert in den `settings`-Prefs.
- Quelle: Commit `f928b65` im Repo `CaptnUseless/schniedify`. Von Simon getestet („Ja läuft“). Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.

## v2.1.6 — 2026-12-28 (Test-Release, Freigabe Simon)
- `latest.json` + `releases/SchniediFy-v2.1.6-debug.apk` (versionCode 56, versionName 2.1.6 per `aapt2 dump badging` verifiziert; SHA-256 `b3a9282d63716429e6e08ad0c2ab3f51b331a3b1399fe89794c4175b2f71c4cd`, 27750496 Bytes).
- Nur Versionsbump gegenüber v2.1.5 — kein Funktionswechsel. Zweck: Update-Popup erneut auf installierten vc55-Builds kontrollieren.
- Quelle: Commit `9e9097b` im Repo `CaptnUseless/schniedify`. Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.


## v2.1.5 — 2026-12-28 (Release über dieses Repo, Freigabe Simon)
- `latest.json` + `releases/SchniediFy-v2.1.5-debug.apk` (versionCode 55, versionName 2.1.5 per `aapt2 dump badging` verifiziert; SHA-256 `ab9d963a0dcf927f3c1c0b47926204185282dba24c466f064931251a8a0c899c`, 27750500 Bytes).
- Verhalten gegenüber v2.1.4: **Update-Popup bei jedem Kaltstart**, solange ein Update ansteht. „Später“ verwirft das Popup nur für die laufende Session (`remember` in `MainScreen`); das persistente Snooze (`UpdateStore.snooze()`/`isSnoozed()`) ist entfernt.
- Quelle: Commit `95feca9` im Repo `CaptnUseless/schniedify`. Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.


## v2.1.4 — 2026-12-28 (Test-Release, Freigabe Simon)
- `latest.json` + `releases/SchniediFy-v2.1.4-debug.apk` (versionCode 54, versionName 2.1.4 per `aapt2 dump badging` verifiziert; SHA-256 `a539c59aa934d6a4827582f490927fcfe47baacbc0eac219c82e340f0e81e23f`, 27750496 Bytes).
- Nur Versionsbump gegenüber v2.1.3 — kein Funktionswechsel. Zweck: Update-Popup beim App-Start auf installierten vc53-Builds kontrollieren.
- Quelle: Commit `bb6c8ce` im Repo `CaptnUseless/schniedify`. Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.


## v2.1.3 — 2026-12-28 (Release über dieses Repo, Freigabe Simon)
- `latest.json` + `releases/SchniediFy-v2.1.3-debug.apk` (versionCode 53, versionName 2.1.3 per `aapt2 dump badging` verifiziert; SHA-256 `d42bc09ddabc44a3eeda4adb27cbb9ae2514aba94eea39f3597c96c2f1e6a9bf`, 27750496 Bytes).
- Inhalt gegenüber v2.1.2: **Update-Popup beim App-Start** — `UpdatePromptDialog` in `ui/MainScreen.kt` folgt dem `UpdateStore`-State (Available → „Herunterladen & installieren“ / „Später“, Downloading → Fortschritt, ReadyToInstall → „Jetzt installieren“); „Später“ persistent pro versionCode (`UpdateStore.snooze()`). Badge + Update-Sektion unverändert.
- Quelle: Commit `2b7a861` im Repo `CaptnUseless/schniedify` (kein Tag gesetzt). Build verifiziert (BUILD SUCCESSFUL); Gerätestest offen (kein Gerät verbunden). Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.


## v2.1.2 — 2026-12-26 (Release über dieses Repo, Freigabe Simon per Telegram)
- `latest.json` + `releases/SchniediFy-v2.1.2-debug.apk` (versionCode 52, versionName 2.1.2 per `aapt2 dump badging` verifiziert; SHA-256 `decd605ed165d5489eb2f695879b9d310b04f5a60e37f828ac0460f4d81f0411`, 27732544 Bytes).
- Inhalt gegenüber v2.0.0 (vc49): **Backup + Restore** — `BackupStore` sichert Playlists + alle `settings`-Prefs als JSON (SAF-Ordner aus den Einstellungen oder `filesDir/backup/`), Restore per Dokumenten-Picker; Downloads werden bewusst nicht gesichert. Dazu **Code-Aufräumung**: `MainActivity.kt` blockweise aufgeteilt in `Theme.kt` + `ui/`-Pakete, totes `QueueSheet`/`KamonPlaybackService` entfernt. Und **Album-Header**: Cover + Buttons scrollen beim Runterscrollen weg (eine `LazyColumn`); die drei Aktions-Buttons stehen jetzt in zwei Reihen (Abspielen volle Breite, Warteschlange + Playlist nebeneinander), damit die Labels nicht mehr gekürzt werden.
- Quelle: Tag `v2.1.2` im Repo `CaptnUseless/schniedify` (Commit b3187d0).
- Am Redmi (Testgerät Nr. 2) verifiziert: Backup-Button → Datei mit Format-Marker, 2 Playlists + 11 Settingsschlüsseln; Album (FR, längste Labels): Buttons einzeilig mit vollem Text, erster Song direkt darunter, nach Swipe Header weg. Restore-Picker und SAF-Ordnerwahl noch nicht gerätgetestet. Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.


## v1.10.0 — 2026-12-26 (Release über dieses Repo, Freigabe Simon per Telegram)
- `latest.json` + `releases/SchniediFy-v1.10.0-debug.apk` (versionCode 46, versionName 1.10.0).
- Inhalt gegenüber v1.9.3: **Mehrsprachigkeit DE/EN/FR** — alle UI-Texte als Android-String-Ressourcen (`values`/`values-en`/`values-fr`, ~180 Strings), Sprachauswahl in den Einstellungen (Gruppe „Allgemein“ → System/Deutsch/English/Français, Persistenz in `settings.xml`, sofortiger Wechsel per `recreate()`/`attachBaseContext`). Lokalisiert u. a. Tabs, Suche, Künstler/Album, Playlists (Favoriten/Zuletzt gehört), Downloads, Player, Einstellungen, Update-Sektion, Fehlermeldungen (Player/Stores) und Android-Auto-Browse-Titel. Logs bleiben Deutsch.
- Quelle: Tag `v1.10.0` im Repo `CaptnUseless/schniedify` (Commit 0216612).
- Am Redmi (Testgerät Nr. 2) per UI-Automation verifiziert: EN-Tap → komplette UI Englisch (Tabs, Suche, „Based on …“), Sprache in `settings.xml` persistiert; FR-Tap → „Recherche“, „Vous aimerez peut-être“, „Basé sur …“. Finaler Build crashfrei. Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.


Release-Historie für dieses Repo (APK + `latest.json`). Verfahren: siehe
`UPDATE-VERFAHREN.md`. **Keine APK ohne Freigabe von Simon veröffentlichen.**

## v1.4 — 2026-12-26 (Release über dieses Repo, Freigabe Simon per Telegram)
- `latest.json` + `releases/SchniediFy-v1.4-debug.apk` (versionCode 37, versionName 1.4 per `aapt2 dump badging` verifiziert; SHA-256 `d42ef3943c563b41c067adb72b601f20bed2dc881aa7339fc6d0852231d91ff5`).
- Inhalt gegenüber v1.3: **Künstler-Zeile in den Suchergebnissen scrollt beim Runterscrollen nach oben weg** — Künstler + Songs jetzt in einer gemeinsamen `LazyColumn` statt festem Block über einer separaten Song-Liste, sodass die Ergebnisliste die volle Höhe bekommt. Dazu **Lade-Latenz A**: `LoadControl` Startpuffer 2,5 s → 1,0 s, Rebuffer-Puffer 1,5 s → 0,5 s (Min-/Max-Puffer 15/50 s und Ziel-Puffer 2 MiB unverändert).
- Quelle: Tag `v1.4` im Repo `CaptnUseless/schniedify` (Commit 6afe9a9).
- Am Redmi (Testgerät Nr. 2) verifiziert: Suche „Queen“ — Künstler-Zeile vor dem Scrollen sichtbar, nach zwei Swipes weg (0 Treffer im UI-Dump), weitere Song-Zeilen im Viewport. Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.

## v1.3 — 2026-12-25 (Release über dieses Repo, Freigabe Simon per Telegram)
- `latest.json` + `releases/SchniediFy-v1.3-debug.apk` (versionCode 36, versionName 1.3 per `aapt2 dump badging` verifiziert; SHA-256 in `latest.json`).
- Inhalt gegenüber v1.21.4: **Künstler- und Albumübersicht** — YouTube-Music-Suche (`YoutubeMusicSearchExtractor`, Filter `music_artists`/`music_albums`/`music_songs`): Künstler-Karten in der Suche (parallel zur Song-Suche), Künstlerseite mit Avatar, Abonnenten, Beschreibung, Beliebte Titel und Album-Raster (Alben / Singles & EPs nach Track-Anzahl; Erscheinungsjahre liefert NewPipeExtractor v0.27.1 nicht), Album-Detail mit Abspielen, Warteschlange, Playlist und Einzel-Downloads. „Künstler ansehen“ im ⋮-Menü aller Titel.
- Quelle: Tag `v1.3` im Repo `CaptnUseless/schniedify` (Commit 41a0d91; Funktions-Commits a7e0e2b + 7345937).
- Am Redmi (Testgerät Nr. 2) verifiziert: Linkin Park (209 Mio. Subs, Alben mit echten Track-Anzahlen, „From Zero“ abspielen → PLAYING), Queen per ⋮-Menü → Künstlerseite. Debug-Build mit demselben Debug-Keystore → In-Place-Update möglich.


## v1.21.4 — 2026-12-25 (Release über dieses Repo, Freigabe Simon per Telegram)
- `latest.json` + `releases/SchniediFy-v1.21.4-debug.apk` (SHA-256 `5e6daa5b9416e509b101b0392e0b84ca34f57533fe0ddae29deabd50bef09f8e`; versionCode 34, versionName 1.21.4 per `aapt2 dump badging` verifiziert).
- Inhalt gegenüber v1.20.0: **YouTube-Links als App-Auswahl** — Intent-Filter für `youtube.com`/`music.youtube.com`/`m.youtube.com` (`/watch`, `/shorts/`, `/live/`, `/embed/`, `/v/`), `youtu.be` und `vnd.youtube` (ohne `autoVerify`, damit Android die Auswahl zeigt); `YoutubeLink.kt` parst die Video-ID, `MainActivity` spielt sie über `onCreate`/`onNewIntent` ab (Metadaten best-effort, Fallback per ID). Einstellungen → „YOUTUBE-LINKS“ mit Einmal-Schritt (YouTube → „Nicht zulassen“, SchniediFy → „Immer fragen“; Package-Visibility-Fix via `<queries>` für `com.google.android.youtube`). Einstellungen-Beschreibungen gekürzt, Such-Hint auf „Youtube Suche“ reduziert.
- Quelle: Tag `v1.21.4` im Repo `CaptnUseless/schniedify` (Commit d2dc11a).
- Am Redmi (Testgerät Nr. 2) verifiziert: Link per Intent wird abgespielt (prepared ~2,8 s, PLAYING), YOUTUBE-LINKS-Sektion sichtbar, Such-Hint einzeilig.
- Debug-Build mit demselben Debug-Keystore wie v1.18.0–v1.20.0 → In-Place-Update möglich.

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
## v1.12.0 — 2026-12-26
- Equalizer wiederhergestellt (aus v1.9.1/vc43, lokalisiert DE/EN/FR):
  Einstellungen → Equalizer, 5 Bänder (−15 … +15 dB), Presets, live am
  ExoPlayer (Framework-Equalizer), persistiert.
- Enthält v1.11.0 (vc47): In-App-Installer statt Browser-Download.
- `latest.json` + `releases/SchniediFy-v1.12.0-debug.apk` (SHA-256 in
  latest.json gepflegt). Debug-Build, persistenter Debug-Keystore.

## v2.0.0 — 2026-12-26
- Umbenennung von v1.12.0/vc48 auf **2.0** (nur Versionsnummern: vc49,
  versionName 2.0.0). Inhalt unverändert: Equalizer (5 Bänder, Presets,
  live) + In-App-Installer.
- `latest.json` + `releases/SchniediFy-v2.0.0-debug.apk` (SHA-256 in
  latest.json gepflegt).
