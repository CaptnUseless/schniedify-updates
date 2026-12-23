# SchniediFy Update-Verfahren (App-seitig integriert seit v1.17.0)

> **Status 2026-12-23:** Die App-seitige Integration ist fertig (v1.17.0:
> `UpdateStore.kt` + Abschnitt „UPDATE" in den Einstellungen — Auto-Check beim
> Öffnen, Statusanzeige, Download mit SHA-256-Prüfung, Installation per
> Knopfdruck über den System-Installer). **Offen ist nur der Repo-Zugang:**
> Dieses Repo ist privat, die App kann `latest.json` + APKs ohne Zugangsdaten
> nicht laden. Entscheidung ausstehend (Simon): Repo öffentlich schalten /
> Read-only-Token in der App / Auslieferung über eigenen Server.

## Grundidee

Installierte SchniediFy-Apps prüfen per `latest.json` aus diesem Repository
auf eine neuere Version und laden bei Bedarf die APK direkt von GitHub.

## Repository-Trennung

| Repository | Inhalt | Sichtbarkeit |
|---|---|---|
| `schniedify` | vollständiger Quellcode, Entwicklungshistorie | **privat** |
| `schniedify-updates` (dieses) | nur veröffentlichte APKs + Metadaten | **privat** (Ziel: irgendwann öffentlich) |

## Ablauf (Release)

1. Im `schniedify`-Repo: Version in `app/build.gradle.kts` erhöhen, Commit, Tag `vX.Y.Z`.
2. Release-APK bauen (`./gradlew assembleRelease` bzw. das gewählte Build-Variante).
3. APK + Eintrag in `latest.json` und `docs/RELEASES.md` in dieses Repo kopieren.
4. Commit + Push. Die App sieht das Update beim nächsten Check.

## latest.json (Schema)

```json
{
  "versionName": "1.12.0",
  "versionCode": 112,
  "apk": "releases/SchniediFy-v1.12.0-release.apk",
  "sha256": "<pruefsumme>",
  "released": "2026-12-23",
  "notes": "Kurze Release-Beschreibung"
}
```

Die App würde `latest.json` per Raw-URL laden, `versionCode` vergleichen und
bei Neuigkeit die APK prüfen (SHA-256) und installieren.

## Voraussetzungen für eine spätere ÖFFENTLICHE Bereitstellung

Ein öffentliches Repository zeigt grundsätzlich den **gesamten Inhalt**
(jede frühere Version, jede Datei, Historie via Commits). Daher:

1. **Nur** APK-Dateien und Metadaten hier — nie Quellcode, nie Schlüssel,
   nie lokale Pfade/Notizen mit privaten Inhalten.
2. **Historie prüfen:** Vor dem Public-Wechsel `git log`/frühe Commits auf
   versehentlich committete Secrets prüfen — Historie ist öffentlich einsehbar.
3. **Keine Release-Signaturen/Keystores** im Repo (Keystore bleibt lokal/sicher).
4. **APK-Signatur:** für Install-Updates über den Play-Store-Pfad bzw.
   „Von unbekannten Quellen" ist die Signatur der installierten App relevant —
   Update-APKs müssen mit demselben Signing-Key signiert sein wie die
   installierte Version (sonst verweigert Android das Update).
5. **Freigabe:** Explicit OK von Simon vor jedem Sichtbarkeitswechsel.

## Sicherheitshinweise

- APKs ohne Simons Freigabe veröffentlichen (verbindliche Regel).
- SHA-256-Prüfsummen in `latest.json` pflegen, damit die App Integrität prüfen kann.
- Alternative für die Zukunft: GitHub Releases (Assets) statt Dateien im Repo —
  dann keine wachsende Git-Historie durch große Binärdateien.