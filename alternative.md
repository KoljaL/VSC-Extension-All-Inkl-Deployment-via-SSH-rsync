# Gegenüberstellung: GitHub Actions + `rsync` (mit Release-Ordnern) vs. `konzept-v2.md`

Datum: 28. Dezember 2026  
Verglichen werden:
- **Bisheriges Konzept (V2):** Eigene macOS-VS-Code-Erweiterung (`ALL-INKL Deploy`) mit zentraler `projects.json`, lokalem Snapshot, Doppel-Dry-Run, In-Place-Transfer und Server-Backup ([konzept-v2.md](./konzept-v2.md)).
- **Vorgeschlagenes Konzept (GH-Releases):** GitHub Actions + SSH/`rsync` (mit `--link-dest` für harte Links) und atomaren Release-Ordnern (`releases/<zeit-sha>/`, `shared/`, `current`-Symlink).

> **Hinweis zu den Zeitwerten:** Die angegebenen Sekunden sind praxisnahe Richtwerte für typische Webprojekte auf ALL-INKL Shared Hosting (z. B. 500–2.000 Dateien, 10–150 MB Code/Assets ohne `uploads/`). Sie hängen von Internet-Upstream, PHP-/npm-Build-Dauer und Serverauslastung ab.

---

## 1. Kurzüberblick: Architektur im Vergleich

| Merkmal                                   | Bisheriges Konzept (`konzept-v2.md`)                         | Vorgeschlagenes Konzept (GH Actions + Release-Ordner)                 |
| ----------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------- |
| **Auslöser im Alltag**                    | Separater VS-Code-Befehl nach/statt Commit                   | Gewohntes **Commit & Sync (Push)** in VS Code                         |
| **Wo läuft der Build/Sync?**              | Lokal auf deinem Mac (macOS / APFS)                          | Auf GitHub-Runner (**Linux**, `ubuntu-latest`)                        |
| **Zielstruktur auf ALL-INKL**             | In-Place direkt in `<remotePath>`                            | `releases/<zeit>-<sha>/` + `shared/` + Symlink `current`              |
| **Nur geänderte Dateien übertragen?**     | **Ja** (`rsync --checksum`)                                  | **Ja** – mit `--link-dest=<vorheriges-release>/`                      |
| **Atomares Umschalten**                   | **Nein** (`--delay-updates` verringert nur das Zeitfenster)  | **Ja** (Symlink-Wechsel in Millisekunden)                             |
| **Versionierung auf dem Server**          | Volle Backup-Kopien (ohne `--link-dest` hoher Platzbedarf)   | Letzte *N* Releases als Ordner (mit Hardlinks sehr platzsparend)      |
| **Rollback auf frühere Version**          | Backup per `rsync` zurückspielen oder alten Commit neu bauen | `current`-Symlink auf älteren Release-Ordner umlegen (**< 1 s**)      |
| **Schutz von `uploads/`, `.env`, SQLite** | Ausschlussfilter in `rsync` (`dataPaths`)                    | Einmalig in `shared/` ausgelagert & in jedes Release verlinkt         |
| **Daten-Sync (Mac ↔ Server)**             | Eingebauter Dialog mit SQLite-`.backup` & Warnungen          | Separates kleines lokales Skript / VS-Code-Task (bewusst getrennt)    |
| **Deploy ohne Commit**                    | **Ja** (Arbeitsstand-Snapshot)                               | **Nein** für Production (für Staging ggf. lokaler `rsync`-Task)       |
| **SSH-Zugangsdaten**                      | Nur lokal in `~/.ssh/config` & macOS-Keychain                | Deploy-Key in **GitHub Secrets** (zentral pro Repo/Environment)       |
| **Dateien im Projekt-Repo**               | Keine (alles in zentraler `projects.json`)                   | Eine kleine Datei `.github/workflows/deploy.yml` (~35–50 Zeilen)      |
| **macOS-NFD-/APFS-Fallen**                | Müssen abgefangen werden (`--iconv`, Case-Collision-Check)   | **Entfallen** für Code-Deploys komplett (Linux → Linux)               |
| **Entwicklungs- & Pflegeaufwand**         | **Sehr hoch** (14 Module, 13 Befehle, 44 Tests)              | **Sehr gering** (ca. 20–45 Min. Setup pro Projekt, reusable Workflow) |

---

## 2. Upload- und Deployment-Zeit im direkten Vergleich

### Wichtiger Punkt vorab: `--link-dest` bei Release-Ordnern
- **Naiver Release-Upload (ohne `--link-dest`):** Ein neuer leerer Ordner `releases/<neu>/` zwingt `rsync`, **100 % aller Dateien neu hochzuladen** – selbst wenn sich nur eine Zeile in `index.php` geändert hat. Bei 100 MB Projektgröße dauert das je nach Upstream jedes Mal 30–120 s+.
- **Richtig umgesetzt (mit `--link-dest=<letztes-release>/`):** `rsync` vergleicht gegen den vorherigen Release-Ordner auf ALL-INKL, überträgt **nur tatsächlich geänderte Dateien über das Netz** und legt für alle unveränderten Dateien sofort Hardlinks auf dem Server an.

### Vergleich pro Szenario (Richtwerte)

| Szenario                                                                              | `konzept-v2.md` (lokal, In-Place)                                                                                          | GH Actions + Release-Ordner **mit `--link-dest`**                                                                                           | GH Actions (naiv **ohne** `--link-dest`) |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **A. Erst-Deployment** (z. B. 1.000 Dateien / 50 MB)                                  | ~30–90 s Upload (lokaler Upstream) + Backup/Checks                                                                         | ~15–25 s Runner-Start + **~5–15 s Upload** (schneller GitHub-Backbone)                                                                      | wie links (~20–40 s gesamt)              |
| **B. Kleine Änderung** (3 Dateien geändert, ~50 KB, ohne Build)                       | **~15–35 s** (Snapshot + Dry-Run 1 + **deine Vorschau-Bestätigung** + Backup + Verify + Dry-Run 2 + Transfer + Post-Check) | **~20–35 s** gesamt (10–20 s Runner-Start, **1–3 s aktiver Upload**, < 1 s Symlink-Switch) – läuft **im Hintergrund**, 0 s eigene Wartezeit | ~35–90 s (alles neu hochgeladen)         |
| **C. Änderung in Build-Projekt** (`npm ci` + Vite-Build, ~15 MB `dist/`)              | **~30–90 s** (lokale Snapshot-Kopie + `npm ci` + Build + 2× Dry-Run + Backup + Transfer)                                   | **~35–75 s** (Runner-Start + gecachtes `npm ci` + Build + **1–4 s Upload** + Switch)                                                        | ~50–120 s                                |
| **D. Große Änderung** (z. B. Framework-Update / `vendor/` neu, 1.500 Dateien / 40 MB) | ~45–120 s (abhängig vom Heim-/Mobil-Upstream)                                                                              | **~35–60 s** (Build + Upload aus Rechenzentrum mit hoher Bandbreite)                                                                        | ~45–90 s                                 |
| **E. Rollback auf vorherige Version**                                                 | **~20–90 s** (Backup-Restore per `rsync` oder Rebuild + Checks)                                                            | **~10–20 s** inkl. Runner-Start – oder **< 1 s** per direktem SSH-Einzeiler                                                                 | wie links                                |
| **F. Deine aktive Zeit / Klicks**                                                     | Hoch: Befehl starten → Quelle/Ziel wählen → Vorschau prüfen → bestätigen → warten                                          | **Minimal:** Committen & `Sync` drücken; VS Code ist sofort wieder frei                                                                     | Minimal                                  |
| **G. Zeitfenster mit gemischtem Stand auf der Website**                               | Mehrere Sekunden (trotz `--delay-updates` nicht atomar)                                                                    | **0 ms** (atomarer Symlink-Wechsel)                                                                                                         | **0 ms**                                 |

### Warum V2 trotz lokalem Ablauf bei kleinen Änderungen nicht schneller ist
In `konzept-v2.md` entsteht die Gesamtdauer kaum durch den eigentlichen Upload, sondern durch die vielen Sicherheits-Zwischenschritte:
1. Lokale Momentaufnahme (oder `git worktree`) anlegen.
2. Dry-Run 1 über SSH (`--checksum`).
3. **Menschliche Pause:** Vorschau im Editor lesen und bestätigen.
4. Vollständiges Server-Backup **ohne `--link-dest`** (dauert bei größeren Projekten je nach Dateizahl mehrere Sekunden bis über eine Minute, lokal auf dem Server).
5. Backup-Verifikation (`rsync --dry-run --checksum`).
6. Dry-Run 2 (TOCTOU-Prüfung).
7. Eigentlicher Transfer.
8. Nachprüfung (`rsync --dry-run --checksum`) + Health-Check + Retention-Cleanup.

Bei GitHub Actions entfällt die manuelle Klick-/Bestätigungspause komplett und der Runner hängt an einer deutlich schnelleren Leitung als ein privater Internetanschluss. Der einzige feste „Kaltstart“-Anteil sind **ca. 10–20 Sekunden**, bis der GitHub-Runner bereitsteht – dafür läuft alles asynchron, während du weiterarbeitest.

---

## 3. Speicherplatz auf ALL-INKL

| Aspekt                                                             | `konzept-v2.md` (ohne `--link-dest`)              | GH Actions + Releases **mit `--link-dest`**                                       |
| ------------------------------------------------------------------ | ------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Beispiel:** 100 MB Code, `retention: 5`, 2 MB Änderung je Deploy | **~600 MB** (Live + 5 vollständige Backups)       | **~110 MB** (1 Basis + 5× geänderte Dateien; unveränderte Dateien sind Hardlinks) |
| **Zusätzliches Risiko bei Webspace-Limit**                         | Deutlich höher (volles Kopieren vor jedem Deploy) | Sehr gering                                                                       |

*Hinweis:* Bei einem Wechsel per **Deployer** oder **eigenem `rsync --link-dest`-Workflow** empfiehlt sich, `keep_releases` (z. B. 5) nach erfolgreichem Health-Check automatisch aufzuräumen.

---

## 4. Ablauf-Beispiel des vorgeschlagenen Konzepts

Ordnerstruktur auf ALL-INKL (Domain zeigt im KAS auf `.../projekt/current` oder `.../projekt/current/public`):

```text
/www/htdocs/w0123456/projekt/
├── current -> releases/20261228-1455-a1b2c3d
├── shared/
│   ├── .env
│   ├── uploads/
│   └── data/app.sqlite
└── releases/
    ├── 20261227-1910-8f9e012/
    ├── 20261228-1020-4c5d678/
    └── 20261228-1455-a1b2c3d/
```

Schritte eines Deployments in GitHub Actions (nach Push auf `main`):
1. Repo auschecken, optional Build ausführen (`npm ci` mit Cache + `npm run build` oder `composer install`).
2. Per SSH das Ziel des aktuellen `current`-Symlinks auslesen (Basis für `--link-dest`).
3. `rsync -rltz --checksum --link-dest="<vorheriges-release>/"` lädt **nur geänderte Dateien** in `releases/<zeit>-<sha>/` hoch; unveränderte Dateien werden sofort hart verlinkt.
4. Symlinks zu `shared/.env`, `shared/uploads` und `shared/data/app.sqlite` im neuen Release anlegen.
5. Atomares Umschalten: `ln -sfn "releases/<zeit>-<sha>" current_tmp && mv -Tf current_tmp current`.
6. Optionaler Health-Check (schlägt er fehl, bleibt `current` unverändert oder wird sofort zurückgeschaltet) + Löschen alter Releases (> 5).

*(Hinweis für PHP: Bei aktivem OPcache kann nach dem Symlink-Wechsel ein kurzes Cache-Reset oder `opcache.validate_timestamps` mit `realpath_cache_ttl` sinnvoll sein, damit sofort der neue Release-Pfad aktiv ist.)*

---

## 5. Sicherheits- und Alltags-Abwägung

### Wo **GitHub Actions + Release-Ordner** klar gewinnt
- **Atomarer Switch & sofortiges Rollback** (V2 kann das nicht).
- **Schnellere echte Uploads** (GitHub-Rechenzentrum + kein macOS-Heimupstream) und **0 s aktive Wartezeit**.
- **Keine macOS-Besonderheiten** (kein NFD/`--iconv`, keine APFS-Case-Collisions bei Code).
- **Minimaler Wartungsaufwand:** Standard-Bausteine statt 14 selbst geschriebener TypeScript-Module.
- **Automatisch im VS-Code-Alltag integriert** (Push = Deploy).
- **Branch-Schutz & Verlaufsprotokoll** direkt bei GitHub.

### Wo **`konzept-v2.md`** Vorteile hat (und wie man das im einfachen Modell löst)
- **Keine SSH-Keys außerhalb deines Macs:** Bei GitHub Actions liegt ein (möglichst eng auf diesen Account beschränkter) Deploy-Key als GitHub-Secret. *Gegenmaßnahme:* Eigener SSH-Key nur für Deploys, GitHub Environment Protection für `production`.
- **Deploy ohne Commit (schnelles Ausprobieren):** Geht bei GitHub Actions erst nach Push. *Gegenmaßnahme:* Falls wirklich nötig, nur für eine **Staging-Subdomain** ein kleines lokales `rsync`-Skript als VS-Code-Task nutzen.
- **Vorschau jeder einzelnen Löschung vor dem Live-Gang:** Bei GH Actions siehst du die geänderten Dateien bereits im Git-Diff/Pull-Request vor dem Push. Durch Release-Ordner werden zudem **keine** alten Live-Dateien während eines Deploys gelöscht – erst beim späteren Aufräumen alter Releases.
- **Bidirektionaler Daten-Sync (`uploads/`, `.env`, SQLite):** Gehört nicht in CI/CD. *Gegenmaßnahme:* Ein kleines, bewusst getrenntes lokales Skript (oder VS-Code-Task), das für SQLite `sqlite3 .backup` + `PRAGMA integrity_check` nutzt.
- **Einmalige Server-Umstellung:** `shared/` und `current` müssen einmalig eingerichtet werden und im KAS muss das DocumentRoot der Domain auf `.../current` (bzw. `.../current/public`) zeigen.

---

## 6. Fazit & Empfehlung

| Wenn dir am wichtigsten ist …                                             | Beste Wahl                                                                                             |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Einfacher Alltag, atomare Releases, < 1 s Rollback, minimaler Aufwand** | **GitHub Actions + `rsync --link-dest` + Release-Ordner** (oder **Deployer** innerhalb von GH Actions) |
| **Schneller Push-Upload ohne Release-Ordner-Umbau im KAS**                | GitHub Actions + direktes `rsync` mit `--exclude` (Rollback per Re-run / `git revert`)                 |
| **Absolut keine SSH-Keys in GitHub**                                      | Zentrales ~50-Zeilen-Shell-Skript (`rsync --link-dest` + Releases) als VS-Code-Task                    |
| **Produktreife Multi-Projekt-GUI ohne Git-Push-Zwang**                    | Verschlanktes `konzept-v2.md` (nach Behebung der Befunde B01–B08 aus `konzept-v2-bewertung.md`)        |

**Kurz gesagt:** Für dich alleine liefert **GitHub Actions + `rsync --link-dest` + Release-Ordner** in Kombination mit deinem bestehenden VS-Code-GitHub-Workflow **höhere Ausfallsicherheit (atomar!), deutlich schnelleres Rollback, geringeren Speicherbedarf und entspanntere Upload-Zeiten** – bei einem Bruchteil des Aufwands von `konzept-v2.md`. Vor dem ersten produktiven Einsatz sollten lediglich zwei Dinge einmalig am ALL-INKL-Account geprüft werden: **Hardlinks (`rsync --link-dest`)** und **atomares Symlink-Umschalten (`ln -sfn` + `mv -Tf`)**.
