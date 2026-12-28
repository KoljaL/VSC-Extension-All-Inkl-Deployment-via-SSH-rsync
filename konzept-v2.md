# Konzept (Version 2): VS-Code-Erweiterung für sicheres Deployment auf ALL-INKL

Stand: 28. Dezember 2026  
Vorgängerfassung: [konzept.md](./konzept.md)  
Änderungsbegründung: [konzept-review.md](./konzept-review.md)

## Inhalt

1. Ziel und Umfang
2. Rahmenbedingungen
3. Grundprinzipien und Grundsatzentscheidungen
4. Einrichtung
5. Konfiguration
6. Ausschlüsse und Datenpfade
7. Befehle und Bedienung
8. Abläufe
9. Sicherheitsarchitektur
10. Backup und Wiederherstellung
11. Journal und Status
12. Module
13. Fehlerbehandlung
14. Testplan und Abnahme
15. Bedenken und Anmerkungen
16. Offene Prüfungen
17. Umsetzungsplan

---

## 1. Ziel und Umfang

Eine lokale VS-Code-Erweiterung deployt mehrere Webprojekte unter macOS über SSH und GNU `rsync` auf ALL-INKL-Webspace. Alle Projekte werden in **einer zentralen Konfigurationsdatei** außerhalb der Projekt-Repositories verwaltet. In den Projekten selbst sind weder Deployment-Skripte noch Zugangsdaten nötig. Die Erweiterung ist für einen einzelnen Entwickler ausgelegt, berücksichtigt aber den abwechselnden Einsatz von mehreren Macs über serverseitige Sperren und Backup-Metadaten.

**In Version 1 enthalten**

- Deploy ohne Commit, Commit ohne Deploy, Ship (Commit und Deploy).
- Durchsuchbare Editor-Vorschau mit vollständiger Änderungs- und Löschliste vor jeder Bestätigung.
- Verifizierte Server-Backups und Wiederherstellung auf dem Server.
- Code-Rollback auf ältere Git-Commits sowie Branch-Schutz für Production.
- Bewusste, einzeln freigegebene Datenübertragung (Uploads, `.env`, SQLite-Datenbanken) in beide Richtungen.
- Konsistente SQLite-Behandlung über lokale `.backup`-Snapshots und `PRAGMA integrity_check`.
- Optionaler lokaler Snapshot-Build je Projekt (inklusive optionaler Build-Umgebungsdateien).
- Atomar geschriebenes Deployment-Journal und priorisierte Statusleisten-Anzeige.

**Nicht in Version 1**

- Atomare Umschaltung per Symlink-Release-Verzeichnissen.
- Herunterladen von Code-Dateien vom Server in das Arbeitsverzeichnis.
- Automatische Auswertung von `.gitignore` als `rsync`-Filter.
- Sicherung oder Übertragung von MySQL-/MariaDB-Datenbanken.
- Unterstützung für Windows und Linux.

---

## 2. Rahmenbedingungen

### 2.1 Umgebung

| Punkt | Stand |
| --- | --- |
| Arbeitsrechner | macOS (APFS, standardmäßig case-insensitive, NFD-Dateinamen möglich) |
| Hosting | ALL-INKL Webspace ab Tarif Premium (Linux, case-sensitive, UTF-8 NFC) |
| Lokale Werkzeuge | `git`, `ssh`, GNU `rsync` ≥ 3.1 (mit `iconv`), `sqlite3`, optional `npm` / `composer` |
| Build | optional je Projekt |
| Serverdaten | je Projekt explizit deklariert |

### 2.2 Belegte und getestete Voraussetzungen

| Aussage | Grundlage |
| --- | --- |
| SSH steht ab Tarif Premium zur Verfügung; Aktivierung im Hauptaccount. | [ALL-INKL: Aktivierung von SSH](https://all-inkl.com/en/support/tutorials/kas/ssh/file-management/activation-of-ssh-only-possible-in-the-main-account_395.html) |
| `rsync`, `ln`, `mv`, `cp`, `rm`, `mkdir`, `find`, `du`, `tar`, `md5sum`, `sha1sum` sind dokumentiert (`df` und `sha256sum` nicht aufgeführt). | [ALL-INKL: Verwendbare SSH-Befehle](https://all-inkl.com/wichtig/anleitungen/kas/ssh/dateiverwaltung/verwendbare-ssh-befehle_281.html) |
| `rsync` läuft lokal und auf dem Server. | eigener Test (exakte Versionen und `--iconv` in Stufe 0 zu protokollieren) |
| Systemdomain `<account>.kasserver.com` verweist direkt auf den ALL-INKL-Server, unabhängig von externen DNS-/Proxy-Einstellungen der Kundendomain. | ALL-INKL-Accountstruktur |

Alle weiteren Annahmen gelten bis zum Abschluss von Kapitel 16 als **vorab zu prüfen**.

---

## 3. Grundprinzipien und Grundsatzentscheidungen

### 3.1 Grundprinzipien

- **Schlanker Prozess-Wrapper:** Die Erweiterung ruft `git`, `rsync`, `ssh` und `sqlite3` direkt auf und implementiert kein eigenes SSH-/SFTP-Protokoll.
- **Keine Geheimnisse in der Konfiguration:** Authentifizierung ausschließlich über SSH-Host-Aliase aus `~/.ssh/config` und den macOS-SSH-Agent (`BatchMode=yes`).
- **Keine lokale Shell:** Alle lokalen Unterprozesse starten über `child_process.execFile` mit expliziten Argumentlisten.
- **Geschlossene Server-Befehlsliste:** Da `ssh` serverseitig immer eine Login-Shell startet, werden nur fest kodierte Befehlsvorlagen mit streng validierten Pfaden ausgeführt.
- **Im Zweifel abbrechen (Fail-Closed):** Jeder Validierungs-, Sperr-, Backup- oder Prüfsummenfehler bricht vor weiteren Änderungen ab.
- **Production ist streng:** Vorschau und Bestätigung sind auf `production` ausnahmslos Pflicht; abweichende Git-Branches und große Löschmengen erfordern zusätzliche Bestätigung.
- **Datenpfade sind standardmäßig unantastbar:** Normale Code-Deployments, Rollbacks und Code-Wiederherstellungen schließen alle `dataPaths` aus.

### 3.2 Grundsatzentscheidungen

| Entscheidung | Begründung |
| --- | --- |
| Deployment direkt in das Zielverzeichnis mit vorherigem verifiziertem Server-Backup | Persistente Dateien (`uploads/`, `.env`, SQLite) verbleiben ohne Umkopieren und ohne Datenverlust an Ort und Stelle. |
| Unveränderliche lokale Momentaufnahme je Lauf | Vorschau, zweiter Vorab-Check und Transfer arbeiten garantiert auf exakt demselben Dateistand. |
| Explizite, reine Ausschlusslisten statt `.gitignore` | `.gitignore`-Semantik weicht von `rsync`-Filtern ab; Verzicht auf Einschlussregeln verhindert Reihenfolgefehler. |
| Hierarchische Trennung `<projekt>/<ziel>/` für alle Sperren, Backups und Journale | Verhindert Namenskollisionen zwischen Projekt- und Ziel-IDs mit Bindestrichen zuverlässig. |
| `--iconv=utf-8-mac,utf-8` und Case-Collision-Prüfung | Verhindert Umlaut-Duplikate (NFD/NFC) auf Linux sowie stilles Überschreiben bei Groß-/Kleinschreibungskonflikten auf APFS. |
| Editor-basierte Vorschau statt rein modaler Dialoge | In VS Code unter macOS blockieren native Modal-Dialoge das Scrollen im Ausgabekanal; ein Vorschau-Tab macht beliebig lange Löschlisten vollständig prüfbar. |

---

## 4. Einrichtung

### 4.1 SSH (`~/.ssh/config`)

Empfohlen wird als `HostName` stets die direkte Serveradresse `<account>.kasserver.com` statt der Kundendomain, damit Proxies (z. B. Cloudflare) oder laufende DNS-Umzüge SSH nicht beeinträchtigen:

```sshconfig
Host allinkl-w0123456
  HostName w0123456.kasserver.com
  User ssh-w0123456
  IdentityFile ~/.ssh/id_ed25519_allinkl
  IdentitiesOnly yes
```

- Die Erweiterung speichert weder Benutzernamen noch Schlüsselpfade oder Passphrasen.
- Schlüssel mit Passphrase werden im macOS-Schlüsselbund hinterlegt: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519_allinkl`.
- Die Erstverbindung erfolgt einmalig manuell im Terminal, um den Server-Fingerprint bewusst in `~/.ssh/known_hosts` aufzunehmen. `StrictHostKeyChecking` wird niemals abgeschaltet.
- Zur Vermeidung von 10+ einzelnen SSH-Handshakes je Lauf nutzt die Erweiterung automatisch OpenSSH-Multiplexing über ein lokales Socket-Verzeichnis mit kurzem Pfad (`/tmp/allinkl-ssh-<uid>/%C`, Modus `0700`, passend zum 104-Byte-Pfadlimit für Unix-Sockets unter macOS).

### 4.2 Lokale Werkzeuge (`rsync` und `sqlite3`)

macOS liefert unter `/usr/bin/rsync` `openrsync` (Protokoll 29 / kompatibel zu 2.6.9) aus, dem benötigte Optionen wie `--delete-delay` und zuverlässiges `--iconv` fehlen. Vorgeschrieben ist GNU `rsync` ≥ 3.1 über Homebrew:

```bash
brew install rsync
/opt/homebrew/bin/rsync --version   # Apple Silicon
/usr/local/bin/rsync --version      # Intel
```

Die Erweiterung prüft vor jedem Lauf die Ausgabe von `<rsyncPath> --version`: `openrsync`, Versionen unter `3.1` oder fehlende `iconv`-Unterstützung führen zum sofortigen Abbruch mit Installationshinweis. Für SQLite-Prüfungen wird standardmäßig `/usr/bin/sqlite3` genutzt.

### 4.3 Lokale Ablage

```text
~/.config/vscode-all-inkl-deploy/                       (Rechte 0700)
├── projects.json                                       zentrale Konfiguration (Rechte 0600 empfohlen)
├── journal/<projekt>/<ziel>/<zeit>-<lauf>.json         ein atomar geschriebenes JSON je Lauf
├── locks/<projekt>/<ziel>.lock                         lokale Prozesssperren
└── backups/<projekt>/<ziel>/<zeit>-<lauf>/             lokale Datensicherungen vor Daten-Downloads
```

Der Pfad zur `projects.json` kann über die VS-Code-Einstellung `allInklDeploy.configPath` überschrieben werden.

---

## 5. Konfiguration

### 5.1 Aufbau

- `tools`: absolute Pfade zu `rsync`, `git`, `ssh`, `sqlite3` sowie zusätzliche Suchpfade (`searchPath`) für Build-Befehle und Git-Hooks.
- `defaults`: globale Sicherheits- und `rsync`-Vorgaben für alle Projekte.
- `projects`: Projektdefinitionen mit lokalem Pfad, optionalem Branch-/Origin-Schutz, Pflichtfeld `dataPaths`, optionalem `build` und mindestens einem Ziel (`targets`).

### 5.2 Beispiel (`projects.json`)

```json
{
  "version": 1,
  "tools": {
    "rsyncPath": "/opt/homebrew/bin/rsync",
    "gitPath": "/usr/bin/git",
    "sshPath": "/usr/bin/ssh",
    "sqlite3Path": "/usr/bin/sqlite3",
    "searchPath": ["/opt/homebrew/bin", "/usr/local/bin"]
  },
  "defaults": {
    "remoteBasePattern": "^/www/htdocs/w[0-9]+/.+/$",
    "chmod": "Du=rwx,Dgo=rx,Fu=rw,Fgo=r",
    "excludes": [
      ".vscode/",
      ".idea/",
      ".gitignore",
      ".gitattributes",
      ".env",
      ".env.*",
      "config.local.php",
      "uploads/",
      "*.sqlite*",
      ".DS_Store",
      "._*",
      "node_modules/",
      "*.log"
    ],
    "maxDeletesBeforeWarning": 20,
    "backupRetention": 5
  },
  "projects": [
    {
      "id": "alpha",
      "name": "Projekt Alpha",
      "localPath": "/Users/name/Sites/projekt-alpha",
      "gitRemote": "git@github.com:name/projekt-alpha.git",
      "productionBranch": "main",
      "extraExcludes": ["cache/", "storage/logs/"],
      "dataPaths": [
        { "remote": "uploads/" },
        { "remote": "data/app.sqlite", "local": "storage/app.sqlite", "type": "sqlite" },
        { "remote": ".env" }
      ],
      "targets": [
        {
          "id": "prod",
          "environment": "production",
          "sshHostAlias": "allinkl-w0123456",
          "remotePath": "/www/htdocs/w0123456/alpha-domain.de/",
          "remoteWorkDir": "/www/htdocs/w0123456/_deploy/",
          "healthCheck": {
            "url": "https://alpha-domain.de/health.php",
            "expectedBodyContains": "OK",
            "timeoutMs": 5000
          }
        },
        {
          "id": "staging",
          "environment": "staging",
          "sshHostAlias": "allinkl-w0123456",
          "remotePath": "/www/htdocs/w0123456/staging.alpha-domain.de/",
          "remoteWorkDir": "/www/htdocs/w0123456/_deploy/",
          "confirmDeploy": false
        }
      ]
    },
    {
      "id": "beta",
      "name": "Projekt Beta",
      "localPath": "/Users/name/Sites/projekt-beta",
      "productionBranch": "main",
      "dataPaths": [],
      "build": {
        "commands": [
          ["npm", "ci"],
          ["npm", "run", "build"]
        ],
        "outputDir": "dist",
        "envFiles": [".env.production"]
      },
      "targets": [
        {
          "id": "prod",
          "environment": "production",
          "sshHostAlias": "allinkl-w0123456",
          "remotePath": "/www/htdocs/w0123456/beta-domain.de/",
          "remoteWorkDir": "/www/htdocs/w0123456/_deploy/"
        }
      ]
    }
  ]
}
```

### 5.3 JSON-Schema (`projects.schema.json`)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "ALL-INKL Deploy Konfiguration",
  "type": "object",
  "required": ["version", "tools", "defaults", "projects"],
  "additionalProperties": false,
  "properties": {
    "version": { "const": 1 },
    "tools": {
      "type": "object",
      "required": ["rsyncPath"],
      "additionalProperties": false,
      "properties": {
        "rsyncPath": { "$ref": "#/definitions/absPath" },
        "gitPath": { "$ref": "#/definitions/absPath", "default": "/usr/bin/git" },
        "sshPath": { "$ref": "#/definitions/absPath", "default": "/usr/bin/ssh" },
        "sqlite3Path": { "$ref": "#/definitions/absPath", "default": "/usr/bin/sqlite3" },
        "searchPath": {
          "type": "array",
          "items": { "$ref": "#/definitions/absPath" },
          "default": []
        }
      }
    },
    "defaults": {
      "type": "object",
      "required": ["remoteBasePattern", "excludes"],
      "additionalProperties": false,
      "properties": {
        "remoteBasePattern": { "type": "string", "minLength": 1 },
        "chmod": { "$ref": "#/definitions/chmodSpec", "default": "Du=rwx,Dgo=rx,Fu=rw,Fgo=r" },
        "excludes": { "$ref": "#/definitions/excludeList" },
        "maxDeletesBeforeWarning": { "type": "integer", "minimum": 1, "default": 20 },
        "backupRetention": { "type": "integer", "minimum": 1, "default": 5 }
      }
    },
    "projects": {
      "type": "array",
      "minItems": 1,
      "items": { "$ref": "#/definitions/project" }
    }
  },
  "definitions": {
    "id": {
      "type": "string",
      "pattern": "^[a-z0-9][a-z0-9_-]*$"
    },
    "absPath": {
      "type": "string",
      "pattern": "^/[^\\r\\n\\u0000]+$"
    },
    "chmodSpec": {
      "type": "string",
      "pattern": "^[DFugoa+=rwxXst,-]+$"
    },
    "remoteDir": {
      "type": "string",
      "pattern": "^/(?!.*//)(?!.*/-)(?!.*(^|/)\\.\\.?(/|$))[A-Za-z0-9._/-]+/$"
    },
    "relPath": {
      "type": "string",
      "pattern": "^(?!/)(?!-)(?!.*//)(?!.*/-)(?!.*(^|/)\\.\\.?(/|$))[A-Za-z0-9._/-]+$"
    },
    "relFile": {
      "type": "string",
      "pattern": "^(?!/)(?!-)(?!.*//)(?!.*/-)(?!.*(^|/)\\.\\.?(/|$))[A-Za-z0-9._/-]*[A-Za-z0-9._-]$"
    },
    "excludeList": {
      "type": "array",
      "items": {
        "type": "string",
        "pattern": "^(?!\\s*[+-][ _])(?!\\s*[!#;])(?!\\s*$)[^\\r\\n\\u0000]+$"
      }
    },
    "dataPath": {
      "type": "object",
      "required": ["remote"],
      "additionalProperties": false,
      "properties": {
        "remote": { "$ref": "#/definitions/relPath" },
        "local": { "$ref": "#/definitions/relPath" },
        "type": { "enum": ["files", "sqlite"], "default": "files" }
      },
      "if": {
        "required": ["type"],
        "properties": { "type": { "const": "sqlite" } }
      },
      "then": {
        "properties": {
          "remote": { "$ref": "#/definitions/relFile" },
          "local": { "$ref": "#/definitions/relFile" }
        }
      }
    },
    "target": {
      "type": "object",
      "required": ["id", "environment", "sshHostAlias", "remotePath", "remoteWorkDir"],
      "additionalProperties": false,
      "properties": {
        "id": { "$ref": "#/definitions/id" },
        "environment": { "enum": ["production", "staging"] },
        "sshHostAlias": {
          "type": "string",
          "pattern": "^[A-Za-z0-9][A-Za-z0-9._-]*$"
        },
        "remotePath": { "$ref": "#/definitions/remoteDir" },
        "remoteWorkDir": { "$ref": "#/definitions/remoteDir" },
        "chmod": { "$ref": "#/definitions/chmodSpec" },
        "confirmDeploy": { "type": "boolean", "default": true },
        "healthCheck": {
          "type": "object",
          "required": ["url"],
          "additionalProperties": false,
          "properties": {
            "url": { "type": "string", "pattern": "^https?://" },
            "expectedBodyContains": { "type": "string" },
            "timeoutMs": { "type": "integer", "minimum": 1000, "maximum": 30000, "default": 5000 }
          }
        }
      },
      "if": {
        "properties": { "environment": { "const": "production" } }
      },
      "then": {
        "properties": { "confirmDeploy": { "const": true } }
      }
    },
    "project": {
      "type": "object",
      "required": ["id", "name", "localPath", "dataPaths", "targets"],
      "additionalProperties": false,
      "properties": {
        "id": { "$ref": "#/definitions/id" },
        "name": { "type": "string", "minLength": 1 },
        "localPath": { "$ref": "#/definitions/absPath" },
        "gitRemote": { "type": "string", "pattern": "^[^-\\r\\n\\u0000]+$" },
        "productionBranch": { "type": "string", "pattern": "^[^-\\s\\r\\n\\u0000][^\\s\\r\\n\\u0000]*$" },
        "extraExcludes": { "$ref": "#/definitions/excludeList" },
        "dataPaths": {
          "type": "array",
          "items": { "$ref": "#/definitions/dataPath" }
        },
        "build": {
          "type": "object",
          "required": ["commands", "outputDir"],
          "additionalProperties": false,
          "properties": {
            "commands": {
              "type": "array",
              "minItems": 1,
              "items": {
                "type": "array",
                "minItems": 1,
                "items": { "type": "string", "minLength": 1 }
              }
            },
            "outputDir": {
              "oneOf": [
                { "const": "." },
                { "$ref": "#/definitions/relFile" }
              ]
            },
            "envFiles": {
              "type": "array",
              "items": { "$ref": "#/definitions/relFile" },
              "default": []
            }
          }
        },
        "targets": {
          "type": "array",
          "minItems": 1,
          "items": { "$ref": "#/definitions/target" }
        }
      }
    }
  }
}
```

### 5.4 Funktion der Felder

| Feld | Funktion |
| --- | --- |
| `tools.rsyncPath`, `gitPath`, `sshPath`, `sqlite3Path` | absolute Programmpfade auf dem Mac |
| `tools.searchPath` | zusätzliche `PATH`-Einträge für Build-Befehle **und** Git-Hooks (wichtig für GUI-gestartetes VS Code unter macOS) |
| `defaults.remoteBasePattern` | regulärer Ausdruck, dem jedes `remotePath` und `remoteWorkDir` entsprechen muss |
| `defaults.chmod`, `target.chmod` | Ziel-Dateirechte für `rsync --perms --chmod=...` |
| `excludes`, `extraExcludes` | globale und projektbezogene Ausschlussmuster |
| `maxDeletesBeforeWarning` | Schwellenwert für hervorgehobene Löschwarnung und verschärfte Bestätigung |
| `backupRetention` | Anzahl aufbewahrter Code-Backups und Datensicherungen je `<projekt>/<ziel>` |
| `localPath`, `gitRemote` | Projektordner (geprüft nach `fs.realpathSync`) und optionaler Sollwert von `git remote get-url origin` |
| `productionBranch` | optionaler erwarteter Git-Branch (z. B. `main`); Abweichung bei `production` erzwingt Zusatzwarnung |
| `dataPaths` | geschützte Datenpfade; Pflichtfeld je Projekt (darf `[]` sein, erzwingt aber bewusste Entscheidung) |
| `dataPaths[].remote`, `local` | Pfad relativ zu `remotePath` bzw. `localPath` (ohne `local` identisch zu `remote`). Verzeichnisse enden auf `/`; `remote` und `local` müssen beide Verzeichnis oder beide Datei sein. |
| `dataPaths[].type` | `sqlite` aktiviert konsistenten `.backup`-Snapshot, `integrity_check` und Begleitdatei-Schutz (`-wal`, `-shm`, `-journal`) |
| `build.commands`, `outputDir`, `envFiles` | Build-Befehle (Argumentlisten), relatives Ausgabeverzeichnis (`.` für gesamte Momentaufnahme) und optionale lokale `.env`-Dateien, die für den Build in die Momentaufnahme kopiert werden |
| `remotePath` | Webroot-Zielverzeichnis auf dem Server |
| `remoteWorkDir` | Arbeitsverzeichnis für Sperren, Code-Backups und Datensicherungen außerhalb aller `remotePath`-Verzeichnisse |
| `confirmDeploy` | `false` ist nur bei `staging` zulässig und überspringt die Rückfrage ausschließlich dann, wenn **keine** Löschungen und keine Warnungen vorliegen |
| `healthCheck` | optionale HTTP(S)-Prüfung unmittelbar nach dem Deployment |

### 5.5 Validierungsregeln über das JSON-Schema hinaus

Der Config Validator sperrt alle Aktionen, sobald mindestens eine Bedingung verletzt ist:

- Projekt-IDs, Ziel-IDs innerhalb eines Projekts oder aufgelöste `localPath`-Werte kommen doppelt vor.
- `defaults.remoteBasePattern` ist kein syntaktisch gültiger regulärer Ausdruck oder passt nicht auf alle `remotePath`- und `remoteWorkDir`-Werte.
- Zwei `remotePath`-Werte (über alle Projekte und SSH-Aliase hinweg) sind identisch oder einer ist Präfix des anderen (verhindert Überschneidungen auch bei verschiedenen SSH-Aliasen auf denselben Account).
- Ein `remoteWorkDir` liegt innerhalb eines `remotePath` oder umschließt ein `remotePath`.
- Bei einem `dataPath` endet nur einer der beiden Werte `remote` / `local` auf `/` (Typkonflikt Datei vs. Verzeichnis).
- Ein lokaler Datenpfad oder eine `build.envFiles`-Datei führt per Symlink aus `localPath` heraus.
- Konfigurierte Binärpfade (`rsyncPath`, `gitPath`, `sshPath`, und falls SQLite-Pfade existieren `sqlite3Path`) fehlen oder sind nicht ausführbar.
- Das erste Element eines `build.commands`-Eintrags beginnt mit `-` oder enthält Leerzeichen/Pfadnavigation `..`.

---

## 6. Ausschlüsse und Datenpfade

### 6.1 Zwei sauber getrennte Filterebenen

Da Quelle (`localPath` bzw. `<snapshot>/<outputDir>`) und Ziel (`remotePath`) bei Build-Projekten oder abweichendem `dataPaths[].local` unterschiedliche Wurzelverzeichnisse besitzen können, unterscheidet der Filter Manager zwei Ebenen (alle Einträge nach UTF-8 **NFC** normalisiert):

1. **Lokaler Snapshot-Filter** (beim Kopieren des Arbeitsstands aus `localPath`):
   - `.git` (ohne `/`, greift auch für Git-Worktree-Dateien),
   - alle `dataPaths[].local` (am Projektwurzelverzeichnis verankert, bei `sqlite` inkl. `-wal`, `-shm`, `-journal`),
   - bei **Nicht-Build-Projekten** zusätzlich `defaults.excludes` und `project.extraExcludes` (spart das Kopieren großer Ordner wie `node_modules/` in `/tmp`),
   - bei **Build-Projekten** `node_modules/` (wird durch z. B. `npm ci` im Snapshot sauber erzeugt).
2. **Transfer- und Server-Backup-Filter** (`rsync --exclude-from`, relativ zu `<quelle>/` bzw. `<remotePath>`):
   - `.git`,
   - `defaults.excludes` und `project.extraExcludes`,
   - alle `dataPaths[].remote` mit führendem `/` verankert (`/<remote>`), bei `sqlite` zusätzlich `/<remote>-wal`, `/<remote>-shm`, `/<remote>-journal`,
   - falls kein Build konfiguriert ist oder `build.outputDir == "."`, zusätzlich `/<local>` (verhindert das versehentliche Hochladen in Git eingecheckter lokaler Datenpfade bei Commit-Deploys),
   - falls `build.outputDir == "."` und `build.envFiles` gesetzt sind, zusätzlich alle `/<envFile>` (damit Build-Hilfsdateien nicht auf dem Server landen).

Es existieren **ausschließlich Ausschlussregeln**. Weder Einschlussregeln (`+ `, `+_`) noch Listen-Resets (`!`) oder Kommentarzeilen (`#`, `;`) sind erlaubt. `--delete-excluded` wird **niemals** übergeben: Ausgeschlossene Pfade werden weder hochgeladen noch auf dem Server gelöscht.

### 6.2 Verhalten der Muster

| Muster | Wirkung |
| --- | --- |
| `uploads/` | jedes Verzeichnis namens `uploads` in beliebiger Tiefe |
| `/uploads/` | nur `uploads/` direkt im Wurzelverzeichnis des Ziels |
| `*.sqlite*` | alle passenden Dateinamen (inkl. `-wal`, `-shm`, `-journal`) in jeder Tiefe |
| `vendor/` | bewusst **nicht** im globalen Standard; bei serverseitig verwaltetem `vendor/` in `extraExcludes` einzutragen |

---

## 7. Befehle und Bedienung

### 7.1 Befehle in der Befehlspalette

| Befehl (`ALL-INKL: …`) | Wirkung | Datenpfade |
| --- | --- | --- |
| Deploy (ohne Commit) | überträgt Arbeitsstand oder `HEAD`-Commit | geschützt |
| Commit (ohne Deploy) | committet ausgewählte Dateien lokal | gesperrt |
| Ship (Commit + Deploy) | committet lokal und deployt genau diesen Commit | geschützt |
| Code-Rollback | deployt einen älteren Git-Commit nach Auswahl | geschützt |
| Server wiederherstellen | spielt ein verifiziertes Code-Backup auf dem Server zurück | geschützt |
| Daten übertragen | überträgt ausgewählte `dataPaths` (Mac ↔ Server) | nur ausgewählte |
| Datensicherung zurückspielen | stellt eine lokale oder serverseitige Datensicherung wieder her | nur gesicherte |
| Server-Abweichungen prüfen | vergleicht `HEAD` (ggf. gebaut) per Dry-Run mit dem Server | nur lesend |
| Verbindung prüfen | prüft SSH, `rsync`/`iconv`, Pfade, `0700`/`.htaccess`-Schutz | nur lesend |
| Journal anzeigen | zeigt Verlauf und letzten bekannten Zielzustand | nur lesend |
| Verwaiste Sperre lösen | entfernt verwaiste lokale oder Server-Sperre nach Inhaberanzeige | nicht betroffen |
| Unklaren Zustand freigeben | hebt Sperre nach manueller Serverkontrolle auf | nicht betroffen |
| Konfiguration öffnen | öffnet `projects.json` mit aktiver JSON-Schema-Prüfung | nicht betroffen |

### 7.2 Projekt-Auflösung, Zielwahl und Vorschau-Bestätigung

- **Workspace-Auflösung:** Entspricht genau ein geöffneter Workspace-Ordner (`realpath`) einem konfigurierten `localPath`, ist dieses Projekt aktiv. Bei Multi-Root-Workspaces mit mehreren Treffern fragt ein `QuickPick` das gewünschte Projekt ab; ohne Treffer bricht der Befehl mit Hinweis ab.
- **Zielwahl:** Hat ein Projekt mehrere Ziele (`staging`, `production`), fragt jede Aktion das Ziel per `QuickPick` **ohne Vorauswahl** ab.
- **Editor-basierte Vorschau statt blockierender Modal-Dialoge:**
  Vor jedem ändernden Vorgang öffnet die Erweiterung ein schreibgeschütztes Vorschau-Dokument (`TextDocumentContentProvider` unter `allinkl-preview:`) im Editor. Es zeigt Kopfdaten (Projekt, Ziel, Environment, `remotePath`, Quelle/Branch/Commit) sowie vollständig durchsuchbar alle neuen, geänderten, Git-ignorierten und zu löschenden Pfade. Parallel steht das vollständige Protokoll im Ausgabekanal `ALL-INKL Deploy`.
- **Bestätigung:**
  Die Freigabe erfolgt über ein `QuickPick` bzw. `InputBox` oben im Fenster, sodass das Vorschau-Dokument im Hintergrund lesbar und scrollbar bleibt. Werden auf `production` mehr als `maxDeletesBeforeWarning` Dateien gelöscht oder bei der Datenübertragung `production`-Daten überschrieben, muss zusätzlich die **Projekt-ID** eingetippt werden.

### 7.3 Statusleiste

Bei Projekten mit mehreren Zielen gilt eine feste Anzeigepriorität, damit ein erfolgreicher `staging`-Lauf niemals ein Problem auf `production` verdeckt:

1. Jedes Ziel mit Status `ZUSTAND UNKLAR` hat höchste Priorität (`$(error) ALL-INKL: Alpha [PROD: ZUSTAND UNKLAR]`).
2. Sonst wird primär das `production`-Ziel angezeigt (bzw. das einzige Ziel); der Tooltip listet alle Ziele einzeln auf.

| Anzeige | Bedeutung |
| --- | --- |
| `ALL-INKL: Alpha [PROD]` | letzter Deploy entspricht lokalem `HEAD` |
| `… ROLLBACK a1b2c3d` | älterer Commit ist auf dem Ziel aktiv |
| `… NICHT COMMITTETER STAND` | Ziel enthält Arbeitsstand- oder Git-ignorierte Dateien |
| `… COMMITTET, NICHT DEPLOYT` | lokaler `HEAD` ist neuer als der letzte erfolgreiche Deploy |
| `… ZUSTAND UNKLAR` | abgebrochener/fehlerhafter Lauf ab Transferbeginn; Ziel ist gesperrt |

### 7.4 Auszug `package.json`

```json
{
  "contributes": {
    "configuration": {
      "title": "ALL-INKL Deploy",
      "properties": {
        "allInklDeploy.configPath": {
          "type": "string",
          "default": "",
          "description": "Optionaler absoluter Pfad zur projects.json (Standard: ~/.config/vscode-all-inkl-deploy/projects.json)"
        }
      }
    },
    "jsonValidation": [
      {
        "fileMatch": "**/vscode-all-inkl-deploy/projects.json",
        "url": "./schemas/projects.schema.json"
      }
    ],
    "commands": [
      { "command": "allInklDeploy.deploy", "title": "ALL-INKL: Deploy (ohne Commit)" },
      { "command": "allInklDeploy.commit", "title": "ALL-INKL: Commit (ohne Deploy)" },
      { "command": "allInklDeploy.ship", "title": "ALL-INKL: Ship (Commit + Deploy)" },
      { "command": "allInklDeploy.rollback", "title": "ALL-INKL: Code-Rollback" },
      { "command": "allInklDeploy.restore", "title": "ALL-INKL: Server wiederherstellen" },
      { "command": "allInklDeploy.dataTransfer", "title": "ALL-INKL: Daten übertragen" },
      { "command": "allInklDeploy.dataRestore", "title": "ALL-INKL: Datensicherung zurückspielen" },
      { "command": "allInklDeploy.checkDrift", "title": "ALL-INKL: Server-Abweichungen prüfen" },
      { "command": "allInklDeploy.checkConnection", "title": "ALL-INKL: Verbindung prüfen" },
      { "command": "allInklDeploy.showJournal", "title": "ALL-INKL: Journal anzeigen" },
      { "command": "allInklDeploy.releaseLock", "title": "ALL-INKL: Verwaiste Sperre lösen" },
      { "command": "allInklDeploy.clearState", "title": "ALL-INKL: Unklaren Zustand freigeben" },
      { "command": "allInklDeploy.openConfig", "title": "ALL-INKL: Konfiguration öffnen" }
    ]
  }
}
```

---

## 8. Abläufe

### 8.1 Momentaufnahme und Build

- **Quellenwahl beim Deploy:**
  Die Rückfrage zwischen `Arbeitsstand` und `Letzter Commit (HEAD)` entfällt **nur**, wenn `HEAD` existiert, `git status --porcelain` leer ist **und** keine nicht-ausgeschlossenen Git-ignorierten Dateien vorhanden sind (d. h. Arbeitsstand und `HEAD` liefern nach Filterung identische Dateien). Existiert noch kein Commit, steht nur `Arbeitsstand` zur Verfügung.
- **Momentaufnahme Arbeitsstand:** Kopie aus `localPath` in ein temporäres Verzeichnis (`0700`) gemäß lokalem Snapshot-Filter (Kap. 6.1). Dateinamen werden auf NFC-Konsistenz und Symlinks auf Verbleib innerhalb der Momentaufnahme geprüft.
- **Momentaufnahme Commit:** `git worktree add --detach <temp> <commit>`. Sind `build.envFiles` konfiguriert, werden diese definierten Dateien aus `localPath` in `<temp>` kopiert.
- **Build:** Läuft ausschließlich in `<temp>` mit erweitertem `PATH` (`tools.searchPath` vorangestellt). Jeder Eintrag aus `build.commands` startet über `execFile`. Übertragen wird `<temp>/<outputDir>` (bzw. `<temp>` bei `.`).
- **Abbruchbedingungen:** Fehlercode ≠ 0 eines Build-Befehls, fehlendes `outputDir` oder komplett leeres `outputDir` (Vermeidung versehentlicher Komplettlöschung am Ziel).

### 8.2 Deploy

| Nr. | Schritt | Bei Fehler / Abweichung |
| --- | --- | --- |
| 1 | Konfiguration, Projektordner, `origin` (falls `gitRemote` gesetzt), Branch-Prüfung (`productionBranch`), lokale & Server-Werkzeuge prüfen | Abbruch, nichts verändert |
| 2 | Arbeitsverzeichnis auf Server absichern (`0700` + `.htaccess`), lokale Sperre und Serversperre setzen, unklaren Zustand prüfen | Abbruch |
| 3 | Unveränderliche Momentaufnahme erzeugen, optional Build ausführen | Abbruch, Temp-Daten aufräumen |
| 4 | Dry-Run 1; Vorschau-Dokument mit neuen, geänderten, ignorierten und gelöschten Pfaden öffnen | Abbruch |
| 5 | Bestätigung einholen (ggf. mit Projekt-ID bei vielen Löschungen auf `production` oder Branch-Abweichung) | Abbruch ohne Änderung |
| 6 | Journal-Eintrag (`phase: "backup"`) schreiben; Code-Backup + `<backup>.meta.json` auf dem Server anlegen und per Dry-Run verifizieren | Abbruch vor jedem Transfer (Ziel unverändert) |
| 7 | Dry-Run 2 ausführen und Dateiliste mit bestätigter Vorschau aus Schritt 4 vergleichen | Abweichung: Abbruch vor Transfer, neue Vorschau nötig |
| 8 | Journal auf `phase: "transfer"` setzen; eigentlicher `rsync`-Transfer | Zustand „unklar“, Wiederherstellung aus Schritt 6 anbieten |
| 9 | Nachprüfung per Dry-Run mit `--checksum`: keine verbleibenden Datei-/Symlink-/Lösch-Unterschiede | Zustand „unklar“, Wiederherstellung anbieten |
| 10 | Optionaler HTTP(S)-Health-Check | Warnung im Dialog & Journal, Wiederherstellung anbieten |
| 11 | Journal auf `phase: "finished", result: "success"` setzen; alte Backups gemäß `backupRetention` bereinigen | Warnung (Deployment selbst gilt als erfolgreich) |
| 12 | Temp-Verzeichnisse/Worktrees bereinigen, SSH-Multiplex-Verbindung und Sperren im `finally`-Block lösen | Hinweis auf verwaiste Sperre |

**Transferbefehl** (in den Schritten 4, 7 und 9 zusätzlich mit `--dry-run`):

```text
<rsync> -rltpzO -s --no-implied-dirs --checksum --itemize-changes
  --iconv=utf-8-mac,utf-8
  --delete-delay --delay-updates
  --chmod=<chmodSpec>
  --exclude-from=<filterdatei>
  -e "<ssh> -o BatchMode=yes -o ConnectTimeout=10 -o ServerAliveInterval=15 -o ServerAliveCountMax=3 -o ControlMaster=auto -o ControlPath=/tmp/allinkl-ssh-<uid>/%C -o ControlPersist=60s"
  -- <quelle>/ <alias>:<remotePath>
```

**Technische Begründung der Optionen:**

- `-p` (`--perms`) + `--chmod=<chmodSpec>`: erzwingt reproduzierbare Dateirechte auf dem Server (unabhängig von `0700` des lokalen Temp-Ordners). Um die bestehenden Rechte des Ziel-Stammverzeichnisses `<remotePath>` (`./`) nicht ungewollt zu verändern, wird dessen Modus vorab beim Verbindungscheck erfasst oder bei abweichendem Gruppenmodus geschont.
- `-O` (`--omit-dir-times`): verhindert Zeitstempel-Änderungen auf Verzeichnissen. Dadurch erzeugen weder neu erstellte Snapshots noch parallele Zugriffe auf ausgeschlossene Unterordner `.d..t......`-Einträge, die Schritt 7 oder Schritt 9 fälschlich als Abweichung werten würden.
- `--iconv=utf-8-mac,utf-8`: konvertiert macOS-NFD-Dateinamen zuverlässig nach Linux-UTF-8-NFC.
- `--checksum`: vergleicht Dateiinhalt statt `mtime`, da Worktrees und Builds neue Zeitstempel erzeugen.
- `--delay-updates` + `--delete-delay`: verkürzt das Zeitfenster gemischter Dateistände auf ein Minimum (ersetzt jedoch kein atomares Symlink-Switching).

### 8.3 Commit ohne Deploy

1. Abbruch bei aktivem Merge, Rebase, Cherry-Pick oder ungelösten Konflikten.
2. Geänderte/unversionierte Dateien ermitteln. Dateien innerhalb von `dataPaths[].local` werden niemals zur Auswahl angeboten; sind sie bereits im Index gestagt, bricht der Vorgang mit klarer Fehlermeldung ab; sind sie bereits in Git getrackt, erscheint eine deutliche Warnung.
3. **Bereits gestagte Änderungen vorhanden:** Dem Benutzer wird ausschließlich angeboten, exakt diesen gestagten Index-Stand zu committen oder abzubrechen (Vorschau im Editor).
4. **Index ist leer:** Der Benutzer wählt die gewünschten Dateien aus und gibt die Commit-Nachricht ein. **Erst unmittelbar vor dem Commit** (nach Hash-Abgleich der ausgewählten Dateien gegen den Anzeigezeitpunkt!) führt die Erweiterung `git add -A -- <auswahl>` aus. Schlägt danach etwas fehl oder bricht ein Hook ab, setzt der `finally`-Block den zuvor leeren Index mit `git reset --` sauber zurück.
5. Vor `git commit` wird der Baum mittels `git write-tree` festgehalten und gegen zwischenzeitliche Änderungen geprüft.
6. `git commit -m <nachricht>` läuft mit `tools.searchPath` im `PATH` (damit lokale Hooks wie `husky`/`lint-staged` funktionieren). Hat ein `pre-commit`-Hook den Baum (`HEAD^{tree}`) verändert, wird dies ausdrücklich gemeldet.

Die Erweiterung führt **kein** `git push` aus.

### 8.4 Ship (Commit + Deploy)

Führt zuerst Kapitel 8.3 aus und startet anschließend Kapitel 8.2 **exakt für den soeben erzeugten Commit-Hash** (über `git worktree`). Weitere nicht mit-committete lokale Änderungen bleiben unberührt. Scheitert das Deployment, bleibt der lokale Commit erhalten und Statusleiste sowie Journal zeigen `COMMITTET, NICHT DEPLOYT`.

### 8.5 Code-Rollback

1. Zeigt die letzten 20 Commits des Repositories an und markiert anhand des Journals, welche Commits bereits erfolgreich auf diesem Ziel aktiv waren.
2. Warnt ausdrücklich, dass **Datenbankinhalte, SQLite-Dateien und Schema-Migrationen nicht zurückgesetzt** werden.
3. Startet den regulären Deploy-Ablauf (Kap. 8.2) für den gewählten Commit – inklusive Snapshot/Build, Vorschau, eigenem Server-Backup und Bestätigung.

### 8.6 Server wiederherstellen (Code-Backup)

1. Liest verfügbare Backups unter `<remoteWorkDir>/backups/<projekt>/<ziel>/` samt ihrer `<name>.meta.json` aus (vorausgewählt ist der `restorePoint` eines fehlgeschlagenen/unklaren Laufs).
2. Setzt lokale und serverseitige Sperren.
3. Bildet den **Wiederherstellungsfilter als Vereinigungsmenge** aus `meta.effectiveExcludes` (Filter zum Zeitpunkt des Backups) und dem aktuellen Projektfilter. Fehlt bei einem Alt-Backup die `.meta.json`, wird gewarnt und mit dem aktuellen Filter + Bestätigung gearbeitet.
4. Führt auf dem Server einen Dry-Run (`rsync --dry-run --delete-delay`) vom Backup ins `remotePath` aus und zeigt die Vorschau im Editor.
5. Nach Bestätigung spielt `rsync` auf dem Server das Backup inklusive `--delete-delay` (ohne `--delete-excluded`) zurück, sodass fehlerhaft hinzugekommene Code-Dateien entfernt werden, während geschützte Datenpfade unberührt bleiben.
6. Verifiziert den Stand per Dry-Run, schreibt das Journal und hebt einen etwaigen Zustand `ZUSTAND UNKLAR` auf.

### 8.7 Daten übertragen

Dieser Befehl überträgt gezielt ausgewählte `dataPaths` in eine gewählte Richtung (**Mac → Server** oder **Server → Mac**).

1. Ziel und Richtung wählen; anschließend einzelne `dataPaths` ankreuzen (keine Vorauswahl).
2. Sperren setzen; Existenz, Gesamtgröße in Bytes und jüngstes Änderungsdatum auf Quelle und Ziel ermitteln (`stat` / `rsync --list-only`). Fehlt ein gewählter Quellpfad, wird abgebrochen.
3. Bei Richtung **Server → Mac** (Download): Prüfung der Quelldateiliste auf **Groß-/Kleinschreibungskonflikte** (z. B. `bild.jpg` und `Bild.jpg` im selben Ordner). Bei Treffer wird vor dem Download abgebrochen, um stillen Datenverlust auf APFS zu verhindern.
4. Vorschau im Editor mit Größen- und Zeitvergleich. Deutliche Warnung, wenn die Quelle leer ist, weniger als 50 % der Zielgröße hat oder älter als das Ziel ist.
5. Bestätigung einholen:
   - Beim Überschreiben auf `production` (Upload) muss immer die **Projekt-ID** eingetippt werden.
   - Bei `type: "sqlite"` muss bestätigt werden, dass die Anwendung auf der Quell- bzw. Zielseite aktuell keine Schreibzugriffe ausführt (Wartungsmodus empfohlen).
   - Beim Download nach lokal wird gewarnt, falls eine Zieldatei in Git getrackt ist.
6. **Zielseite vollständig sichern** (Server: `data-backups/<projekt>/<ziel>/<zeit>-<lauf>/`; Mac: `~/.config/vscode-all-inkl-deploy/backups/<projekt>/<ziel>/<zeit>-<lauf>/`) und Sicherung prüfen.
7. **Übertragung durchführen:**
   - **Typ `files`:** `rsync` **ohne** `--delete` (additiv/aktualisierend), mit `--iconv=utf-8-mac,utf-8` und Ausschluss von `.git`, `.DS_Store` und `._*`.
   - **Typ `sqlite` (Upload Mac → Server):**
     1. Lokal erzeugt `<sqlite3Path> <lokaleDB> ".backup '<temp>/clean.sqlite'"` einen konsistenten, WAL-freien Einzeldatei-Snapshot.
     2. Lokal prüft `<sqlite3Path> <temp>/clean.sqlite "PRAGMA integrity_check;"` auf exakt `ok`.
     3. Upload von `clean.sqlite` per `rsync --ignore-times` auf `<remotePath>/<remote>`.
     4. Erst nach erfolgreichem Upload werden etwaige veraltete Begleitdateien `<remote>-wal`, `<remote>-shm` und `<remote>-journal` auf dem Server entfernt.
   - **Typ `sqlite` (Download Server → Mac):**
     1. Download von `<remote>` sowie – falls auf dem Server vorhanden – `<remote>-wal` und `<remote>-journal` (`--ignore-times`) in ein **lokales Temp-Verzeichnis**.
     2. Im Temp-Verzeichnis führt `sqlite3` zuerst `PRAGMA integrity_check;` aus und erzeugt bei Erfolg per `.backup` eine bereinigte Einzeldatei. Schlägt `integrity_check` fehl (z. B. wegen paralleler Server-Schreibzugriffe), wird abgebrochen, **bevor** die lokale Datenbank verändert wird!
     3. Erst nach bestandener Prüfung ersetzt die bereinigte Datei die lokale Zieldatei, und lokale alte `-wal`/`-shm`/`-journal`-Reste werden entfernt.
8. Nachprüfung, Journal abschließen, alte Datensicherungen gemäß `backupRetention` bereinigen, Sperren lösen.

### 8.8 Datensicherung zurückspielen

1. Ziel, Ort der Sicherung (Server-Datensicherung oder lokale Datensicherung) und Sicherungsstand auswählen.
2. Vorschau der Änderungen anzeigen; Bestätigung einholen (auf `production` mit Eingabe der Projekt-ID).
3. Aktuellen Datenstand nochmals sichern, damit auch das Zurückspielen umkehrbar bleibt.
4. Den gesicherten Datenpfad exakt auf den Stand der Sicherung zurücksetzen – bei Verzeichnissen hier bewusst **mit** `--delete-delay` (innerhalb des gesicherten Datenpfads, unter Ausschluss von `.git`, `.DS_Store`, `._*`), damit fälschlich hochgeladene Dateien wieder verschwinden; bei SQLite inklusive Bereinigung der Begleitdateien.

### 8.9 Server-Abweichungen prüfen (Drift-Check)

Erzeugt eine temporäre Momentaufnahme von `HEAD` (bei Build-Projekten inklusive Ausführung des Builds im Worktree, nach kurzem Hinweis) und führt den Dry-Run aus Kapitel 8.2 gegen das gewählte Ziel aus, ohne Sperren zu verändern oder Daten zu schreiben. Das Vorschau-Dokument zeigt sämtliche Abweichungen einschließlich Dateien, die nur auf dem Server existieren.

---

## 9. Sicherheitsarchitektur

### 9.1 Pfad-, Argument- und Webschutz-Regeln

- Remote-Pfade erlauben ausschließlich `A–Z a–z 0–9 . _ - /`, müssen absolut sein, dürfen weder `//` noch `.`/`..`-Segmente noch mit `-` beginnende Segmente enthalten und müssen `defaults.remoteBasePattern` erfüllen.
- SSH-Host-Aliase dürfen nicht mit `-` beginnen.
- Vor Datei- und Pfadargumenten steht konsequent `--`.
- Symlinks innerhalb einer Momentaufnahme dürfen niemals auf Ziele außerhalb der Momentaufnahme zeigen (`realpath`-Prüfung).
- **Doppelter Schutz für `remoteWorkDir` gegen HTTP-Abruf:**
  Da `<account>.kasserver.com` auf `/www/htdocs/<account>/` zeigen kann, wird `remoteWorkDir` zweifach abgesichert:
  1. `remoteWorkDir` sowie `locks/`, `backups/` und `data-backups/` erhalten Dateimodus **`0700`** (`drwx------`), sodass der Webserver-Prozess (`www-data`) schon auf Linux-Kernel-Ebene keinen Lese- oder Durchquerungszugriff hat.
  2. Zusätzlich wird per `rsync` eine Datei `<remoteWorkDir>/.htaccess` mit Inhalt `Require all denied` (Modus `0644`, damit Apache sie lesen und mit `403 Forbidden` beantworten kann, falls `remoteWorkDir` selbst `0750`/`0755` bräuchte; die Unterordner `backups/`, `data-backups/` und `locks/` bleiben strikt `0700`) abgelegt und vor jedem Lauf geprüft.
- Lokale Temp-Ordner entstehen über `fs.mkdtemp` (`0700`); beim Start der Erweiterung werden verwaiste Temp-Ordner bereinigt und `git worktree prune` ausgeführt.

### 9.2 Abschließende Liste erlaubter Remote-Befehlsvorlagen

Alle über `ssh <alias> <vorlage>` ausgeführten Kommandos stammen aus dieser festen Vorlagenliste; Variablen sind vorab streng regulär validierte Pfade bzw. IDs und werden zusätzlich einfach in POSIX-Single-Quotes eingeschlossen:

| Zweck | Vorlage |
| --- | --- |
| Verbindung & `rsync`-Version | `true`, `rsync --version` |
| Pfad-/Typ-/Größen-/Zeitabfrage | `test -d -- '<pfad>'`, `test -e -- '<pfad>'`, `stat -c '%F|%a|%s|%Y' -- '<pfad>'` |
| Geschütztes Arbeitsverzeichnis anlegen | `mkdir -p -m 700 -- '<workDir>/locks/<projekt>' '<workDir>/backups/<projekt>/<ziel>' '<workDir>/data-backups/<projekt>/<ziel>' && chmod 700 -- '<workDir>/locks' '<workDir>/backups' '<workDir>/data-backups'` |
| `.htaccess` & Backup-Metadaten schreiben | `rsync` einer lokal erzeugten `.htaccess` bzw. `<lauf>.meta.json` nach `<workDir>/...` |
| Serversperre setzen & Inhaber eintragen | `mkdir -- '<sperre>' && mkdir -- '<sperre>/<kennung>'` |
| Sperr-Inhaber auslesen | `find '<sperre>' -mindepth 1 -maxdepth 1` |
| Serversperre regulär lösen (inhaber-sicher) | `rmdir -- '<sperre>/<kennung>' && rmdir -- '<sperre>'` |
| Verwaiste Serversperre bewusst lösen | `rm -rf -- '<sperre>'` (nur über Befehl „Verwaiste Sperre lösen“ unterhalb `<workDir>/locks/`) |
| Code-Backup, Verifikation & Restore | `rsync -rltpO -s --checksum [--dry-run] [--delete-delay] --exclude-from=- -- '<quelle>/' '<ziel>/'` (Filter über `stdin`) |
| Server-Datensicherung & Daten-Restore | `rsync -rltpO -s [--dry-run] [--delete-delay] --exclude=.git --exclude=.DS_Store --exclude='._*' -- '<quelle>' '<ziel>'` |
| Backups auflisten & alte Backups löschen | `find '<basis>' -mindepth 1 -maxdepth 1`, `rm -rf -- '<basis>/<name>' '<basis>/<name>.meta.json'` |
| Verzeichnisgröße ermitteln | `du -sk -- '<pfad>'` |
| SQLite-Begleitdateien am Ziel bereinigen | `rm -f -- '<datei>-wal' '<datei>-shm' '<datei>-journal'` |

`rm -rf` ist ausschließlich unterhalb von `<remoteWorkDir>/locks/` und `<remoteWorkDir>/(data-)backups/` zulässig. Im eigentlichen `remotePath` löscht außer der gezielten SQLite-Begleitdatei-Bereinigung ausschließlich `rsync` mit geprüftem Filter.

### 9.3 Lokale Sperre

- Datei `~/.config/vscode-all-inkl-deploy/locks/<projekt>/<ziel>.lock`, atomar angelegt mit `fs.openSync(pfad, 'wx', 0o600)` plus In-Memory-Set im aktuellen Extension-Host.
- Inhalt (JSON): `pid`, `processStart` (ausgelesen über `/bin/ps -p <pid> -o lstart=` mit `LC_ALL=C`), `hostname`, `token` (UUID), `action`, `startedAt`.
- Eine Sperre gilt als verwaist, wenn `pid` nicht mehr existiert (`process.kill(pid, 0)` liefert `ESRCH`) oder `LC_ALL=C ps -p <pid> -o lstart=` nicht mit `processStart` übereinstimmt (Schutz gegen wiederverwendete PIDs unter macOS).
- Reguläres Freigeben prüft zwingend die Übereinstimmung von `token`.

### 9.4 Serversperre

- Wird in einem einzigen atomaren SSH-Schritt angelegt: `mkdir -- '<sperre>' && mkdir -- '<sperre>/<kennung>'` unter `<remoteWorkDir>/locks/<projekt>/<ziel>.lock`.
- `<kennung>` besteht aus bereinigtem Hostnamen, UTC-Zeitstempel und `runId`.
- Reguläres Lösen im `finally`-Block nutzt **`rmdir -- '<sperre>/<kennung>' && rmdir -- '<sperre>'`**. Hat ein zweiter Rechner eine hängende Sperre inzwischen manuell gelöst und neu belegt, schlägt `rmdir` auf `<kennung>` fehl, ohne die fremde aktive Sperre zu beschädigen.
- Automatisch wird eine Serversperre beim Start niemals gelöscht; hierfür dient ausschließlich der bestätigungspflichtige Befehl „Verwaiste Sperre lösen“.

### 9.5 Unklarer Zustand (`ZUSTAND UNKLAR`)

Sobald ein Lauf die Phase `transfer` im Journal erreicht (unmittelbar vor der ersten Veränderung am Ziel) und nicht regulär `phase: "finished"` mit verifiziertem Nachprüfungs-Dry-Run erreicht (z. B. Verbindungsabbruch, Benutzerabbruch, VS-Code-Absturz, Abweichung in Schritt 9), gilt dieses `<projekt>/<ziel>` als **unklar**. Deploy, Ship, Rollback und Datenübertragung auf dieses Ziel sind gesperrt, bis entweder „Server wiederherstellen“ / „Datensicherung zurückspielen“ erfolgreich durchlief oder der Benutzer „Unklaren Zustand freigeben“ nach eigener Prüfung bestätigt.

---

## 10. Backup und Wiederherstellung

```text
<remoteWorkDir>/                                                   (.htaccess: Require all denied)
├── locks/<projekt>/<ziel>.lock/<kennung>/                         (0700)
├── backups/<projekt>/<ziel>/                                      (0700)
│   ├── <zeit>-<lauf>/                                             Code-Backup
│   └── <zeit>-<lauf>.meta.json                                    Metadaten & effectiveExcludes
└── data-backups/<projekt>/<ziel>/                                 (0700)
    ├── <zeit>-<lauf>/                                             Datensicherung
    └── <zeit>-<lauf>.meta.json                                    Metadaten & gesicherte dataPaths
```

- **Code-Backup:** vollständige serverseitige Kopie aller verwalteten Dateien aus `remotePath` vor jedem Deploy/Ship/Rollback; Datenpfade und Excludes sind ausgeschlossen. Die zugehörige `.meta.json` speichert `runId`, `projectId`, `targetId`, `createdAt`, `previousCommit` (falls bekannt) und `effectiveExcludes` (damit auch ein anderer Mac das Backup mit dem korrekten Vereinigungsfilter wiederherstellen kann).
- **Datensicherung:** entsteht vor jeder Datenübertragung und vor jedem Zurückspielen einer Datensicherung auf der jeweiligen Zielseite (bei SQLite inklusive vorhandener `-wal`- und `-journal`-Dateien).
- **Pflicht-Verifikation:** Jedes Backup wird unmittelbar nach Erstellung per `rsync --dry-run --checksum` geprüft. Schlägt Erstellung oder Prüfung fehl (z. B. wegen erschöpftem Webspace-Kontingent), bricht der Lauf ab, bevor das Ziel berührt wird.
- **Aufbewahrung (`backupRetention`):** Alte Stände samt `.meta.json` werden erst nach vollständig erfolgreichem Lauf bereinigt. Backups, auf die ein unklarer Lauf als `restorePoint` verweist, sind von der Bereinigung ausgenommen.

| Situation | Weg zurück |
| --- | --- |
| Fehler oder Abbruch während eines Deployments | `ALL-INKL: Server wiederherstellen` |
| Neue Code-Version zeigt fachliche Fehler | `ALL-INKL: Server wiederherstellen` oder `ALL-INKL: Code-Rollback` |
| Gezielter Rücksprung auf älteren Git-Stand | `ALL-INKL: Code-Rollback` |
| Datenpfad (`uploads/`, `.env`, SQLite) versehentlich überschrieben | `ALL-INKL: Datensicherung zurückspielen` |
| Datenbankschema durch Anwendung migriert | **nicht** Teil dieser Erweiterung (manuelle Migration / Backup der DB vorab) |

---

## 11. Journal und Status

Je Lauf wird unter `~/.config/vscode-all-inkl-deploy/journal/<projekt>/<ziel>/<zeit>-<lauf>.json` eine eigene Datei geführt und bei jedem Phasenwechsel (`backup` → `transfer` → `finished`) atomar aktualisiert (Schreiben in Temp-Datei im selben Ordner, `fsync`, `rename`).

```json
{
  "runId": "20261228T101500Z-7f3a",
  "projectId": "alpha",
  "targetId": "prod",
  "environment": "production",
  "action": "deploy",
  "source": {
    "branch": "main",
    "commit": "a1b2c3d4e5f6",
    "uncommitted": false,
    "includedIgnored": false
  },
  "phase": "finished",
  "result": "success",
  "startedAt": "2026-12-28T10:15:00Z",
  "finishedAt": "2026-12-28T10:15:24Z",
  "effectiveExcludes": [
    ".git",
    ".vscode/",
    "/uploads/",
    "/data/app.sqlite",
    "/data/app.sqlite-wal",
    "/data/app.sqlite-shm",
    "/data/app.sqlite-journal",
    "/.env"
  ],
  "transferred": ["index.php", "src/App.php"],
  "deleted": ["legacy.php"],
  "healthCheck": { "passed": true, "statusCode": 200 },
  "error": null,
  "restorePoint": "backups/alpha/prod/20261228T101500Z-7f3a/"
}
```

- Die Statusleiste berechnet ihren Zustand ausschließlich aus dem letzten Journal-Eintrag je `<projekt>/<ziel>` und dem aktuellen Git-Status des offenen Ordners.
- Eine unlesbare oder nicht auf `phase: "finished"` stehende jüngste Journal-Datei mit `phase: "transfer"` versetzt das Ziel automatisch in `ZUSTAND UNKLAR`.
- Das Journal speichert niemals Dateiinhalte, Umgebungsvariablen oder Zugangsdaten.

---

## 12. Module

| Modul | Aufgabe (Eingabe → Ausgabe) | Prüfungen und Fehlerverhalten |
| --- | --- | --- |
| Config Manager | Dateipfad → geladene Konfiguration | fehlende/unlesbare Datei: klarer Einrichtungsfehler |
| Config Validator | Rohkonfiguration → typisierte Konfiguration oder Fehlerliste | JSON-Schema + Regeln aus 5.5; jeder Fehler sperrt alle Befehle |
| Project Resolver | VS-Code-Workspace → Projekt & gewähltes Ziel | `realpath`, Multi-Root-Auswahl, `origin`- & Branch-Prüfung |
| Safety Manager | Aktion & Ziel → Sperr-Handle & Benutzerfreigabe | lokale Sperre (`LC_ALL=C ps`), Serversperre (`rmdir`-sicher), `ZUSTAND UNKLAR`, Projekt-ID-Abfrage |
| Filter Manager | Projekt, Modus & `outputDir` → NFC-normalisierte Filterlisten | Trennung Snapshot- vs. Transferfilter, Vereinigungsfilter für Restore |
| Process Runner | Binärpfad, Argumente, Optionen → `stdout`, `stderr`, Exit-Code | ausschließlich `execFile`, Timeout, `AbortSignal`, SSH-Multiplex-Pfad |
| Git Manager | Projektordner → Status, Ignoriertes, transaktionaler Commit, Worktree | Schutz der `dataPaths`, Index-Reset bei Abbruch, `worktree prune` |
| Build Manager | Momentaufnahme & `build` → geprüftes `outputDir` | `envFiles` kopieren, `searchPath` setzen, Abbruch bei leerem Ergebnis |
| Rsync Parser | `--itemize-changes`-Ausgabe → strukturierte Änderungsliste | saubere Auswertung von Neu, Geändert, Gelöscht, Symlinks, Rechten |
| Deployment Manager | Quelle & Ziel → Deployment-Ergebnis | exakte Schrittfolge aus 8.2 inkl. Doppel-Dry-Run & Nachprüfung |
| Data Transfer Manager | `dataPaths` & Richtung → Übertragungsergebnis | Case-Collision-Check, Größen-/Alterswarnung, SQLite-`.backup` & `integrity_check` |
| Backup Manager | Ziel → verifiziertes Backup + `.meta.json` / Restore | `0700` + `.htaccess`-Prüfung, löscht nur unterhalb `remoteWorkDir` |
| Journal & Status Manager | Lauf-Events → atomare JSON-Dateien & Statusleiste | `fsync` + `rename`, Multi-Target-Priorisierung in Statusleiste |
| Preview & UI Manager | Änderungsdaten → `allinkl-preview:`-Editor & QuickPicks | nicht-blockierende Vorschau aller Löschungen vor Bestätigung |

Abhängigkeitsrichtung: `Commands / UI` → `Deployment / Data Transfer Manager` → `Safety / Filter / Git / Build / Backup / Rsync Parser / Journal` → `Process Runner`.

---

## 13. Fehlerbehandlung

- Jede Fehlermeldung benennt eindeutig: **Phase/Schritt**, **ausgeführten Befehl** (ohne Geheimnisse), **Exit-Code / Ursache** und **aktuellen Zustand des Servers** (`unverändert` vs. `ZUSTAND UNKLAR – Backup verfügbar`).
- Spezifische `rsync`-Exit-Codes (wie Code `24` bei verschwundenen Laufzeitdateien während des Server-Backups oder Code `12`/`255` bei SSH-/Speicherplatzfehlern) werden mit verständlichen Hinweisen übersetzt (z. B. Hinweis auf fehlenden `extraExcludes`-Eintrag für Cache-/Session-Ordner).
- Ändernde Befehle werden **niemals** automatisch wiederholt.
- Wiederherstellungen werden bei Bedarf direkt angeboten, aber nie ohne Vorschau und Bestätigung gestartet.
- Der Ausgabekanal `ALL-INKL Deploy` protokolliert jeden Lauf mit Zeitstempeln, effektiver Filterliste und ungefilterter `rsync`-Ausgabe.

---

## 14. Testplan und Abnahme

Sämtliche Tests werden zunächst gegen ein isoliertes Testziel auf dem ALL-INKL-Account ohne produktive Daten ausgeführt.

### 14.1 Konfiguration und Zuordnung

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T01 | nicht konfigurierter Ordner geöffnet | Meldung „Kein ALL-INKL-Projekt zugeordnet“ | keine SSH-Verbindung |
| T02 | `origin` weicht von `gitRemote` ab | Abbruch mit Soll- und Ist-URL | nichts übertragen |
| T03 | unbekannter SSH-Alias | Verbindungsfehler im Vorab-Check | nichts verändert |
| T04 | `remotePath` mit `..`, Leerzeichen, `//` oder `;` | Schema-/Validierungsfehler | kein Befehl gebaut |
| T05 | überlappende `remotePath` oder `remoteWorkDir` im Ziel | Validierungsfehler | alle Aktionen gesperrt |
| T06 | Exclude `+ uploads/`, `+_uploads/` oder `!` | Validierungsfehler | Ausschlussgarantie hält |
| T07 | Projekt mit `staging` und `production` | Zielwahl ohne Vorauswahl | keine Verwechslung |
| T08 | `dataPaths` fehlt in Projektkonfiguration | Schemafehler | explizite Deklaration erzwungen |
| T39 | Projekte `shop-eu`/`test` und `shop`/`eu-test` teilen `remoteWorkDir` | getrennte Ordner `locks/shop-eu/test.lock` vs. `locks/shop/eu-test.lock` | keinerlei Sperr- oder Backup-Kollision |
| T40 | Deploy auf `production` von Branch `feature/x` bei `productionBranch: "main"` | deutliche Branch-Warnung + Zusatzbestätigung | kein versehentlicher Feature-Deploy |

### 14.2 Schutz, Vorschau und Löschungen

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T09 | verschachtelte `uploads/` und `.sqlite` auf dem Server | nicht in Änderungs-/Löschliste | bytegleich erhalten |
| T10 | Server-SQLite gefüllt, lokale SQLite leer | regulärer Deploy ignoriert beide | Server-SQLite unverändert |
| T11 | `app.sqlite` mit `-wal`/`-shm` als `type: "sqlite"` | Haupt- und Begleitdateien geschützt | keine Löschung |
| T12 | nicht deklariertes Verzeichnis auf dem Server | erscheint im Vorschau-Editor unter „Zu löschen“ | keine Löschung ohne Bestätigung |
| T13 | 500 Löschungen auf `production` | Vorschau-Editor frei scrollbar + Projekt-ID-Abfrage | volle Einsicht vor Bestätigung |
| T14 | `vendor/` nur auf dem Server und nicht in `extraExcludes` | erscheint vollständig in Löschvorschau | bewusste Entscheidung |
| T41 | Webzugriff schreibt während Schritt 8 in ausgeschlossenes `uploads/` | `-O` verhindert Verzeichnis-Zeitstempel-Fehlalarm in Schritt 9 | Deploy endet regulär erfolgreich |

### 14.3 Datenübertragung und SQLite

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T15 | kleinere/ältere lokale SQLite nach `production` hochladen | Größen-/Alterswarnung + Projekt-ID + `.backup`-Snapshot | Server-Sicherung vorhanden, konsistenter Upload |
| T16 | Download vom Server über bestehende lokale Daten | Vorschau mit Bytegrößen & Änderungsdaten, lokale Sicherung | umkehrbar |
| T17 | Verbindungsabbruch während Daten-Upload | `ZUSTAND UNKLAR` | Server-Datensicherung rückspielbar |
| T18 | alte `-wal` auf Zielseite bei SQLite-Upload | nach erfolgreichem Upload von `clean.sqlite` entfernt | keine WAL-Vermischung |
| T19 | regulärer Deploy unmittelbar nach Datenübertragung | `dataPaths` wieder vollständig ausgeschlossen | Freigabe war strikt einmalig |
| T42 | Download einer während Schreibzugriff beschädigten Server-SQLite | `PRAGMA integrity_check` im Temp-Ordner schlägt fehl → Abbruch | lokale SQLite bleibt unversehrt |
| T43 | Server-Ordner `uploads/` enthält `Bild.jpg` und `bild.jpg` | Case-Collision-Prüfung bricht vor Download nach macOS ab | kein stilles Überschreiben auf APFS |

### 14.4 Deploy, Build und Git

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T20 | Git sauber, aber nicht-ausgeschlossene Git-ignorierte Datei vorhanden | Quellenwahl `Arbeitsstand` vs. `HEAD` erscheint; Ignoriertes markiert | keine stille Übertragung |
| T21 | Serverdatei ändert sich zwischen Vorschau (Schritt 4) und Schritt 7 | Abbruch in Schritt 7 vor Transfer | nichts überschrieben |
| T22 | Build scheitert oder `outputDir` ist leer | sofortiger Abbruch | Ziel unverändert |
| T23 | bereits gestagte Änderungen vor „Commit“ | nur gestagten Stand committen oder abbrechen | keine fremden Dateien im Commit |
| T24 | Benutzer bricht Commit-Nachricht bei vorher leerem Index ab | Index bleibt leer / wird zurückgesetzt | Dateiauswahl beim nächsten Lauf frei |
| T25 | Upload scheitert bei „Ship“ nach erfolgreichem Commit | Status `COMMITTET, NICHT DEPLOYT` | kein falscher Erfolgsstatus |
| T26 | Commit ohne Deploy, danach lokale Weiterarbeit | `Letzter Commit (HEAD)` gezielt deploybar | offene Änderungen bleiben lokal |
| T27 | Commit-Deploy nach vorherigem Arbeitsstand-Deploy | Warnung vor Überschreiben uncommitteter Serveränderungen | bewusste Entscheidung |
| T44 | Build-Projekt mit `build.envFiles: [".env.production"]` | Build liest `.env.production`, überträgt sie aber nicht ins Web | Build gelingt ohne Secret-Leak |

### 14.5 Abbruch, Parallelität, Wiederherstellung und Plattform

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T28 | SSH bricht während Schritt 8 ab | `ZUSTAND UNKLAR`, Wiederherstellung angeboten | Folgeläufe gesperrt |
| T29 | Benutzer bricht Schritt 8 ab | wie T28 | wie T28 |
| T30 | VS Code stürzt während Schritt 8 ab | Neustart erkennt `phase: "transfer"` + verwaiste Sperre | kein stiller Weiterlauf |
| T31 | zwei VS-Code-Fenster auf demselben Mac | lokaler Lock blockiert zweites Fenster | nur ein Schreiber |
| T32 | Rechner B löst hängende Sperre von A; A läuft noch in `finally` | `rmdir <sperre>/<kennung-A>` auf A schlägt fehl, Sperre von B hält | aktive Sperre von B bleibt intakt |
| T33 | Webspace-Kontingent reicht nicht für Backup (Schritt 6) | Abbruch vor Schritt 8 | Ziel unverändert |
| T34 | HTTP-Abruf auf `<kasserver-url>/_deploy/backups/` | `403 Forbidden` / `404` dank `0700` + `.htaccess` | Backups öffentlich unzugänglich |
| T35 | neue Uploads nach Code-Backup, danach „Server wiederherstellen“ + später ergänztes `dataPath` | Vereinigungsfilter aus `.meta.json` + aktuellem Filter schützt beides | kein Datenverlust, fehlerhafte neue Code-Dateien gelöscht |
| T36 | Code-Rollback nach DB-Schemaänderung | ausdrücklicher Warnhinweis | Datenbank unangetastet |
| T37 | `/usr/bin/rsync` (`openrsync`) eingetragen | Abbruch mit Homebrew-Hinweis | kein Lauf mit ungeeignetem `rsync` |
| T38 | Dateinamen mit Umlauten (`äöüß`, NFD auf Mac) | `--iconv=utf-8-mac,utf-8` speichert NFC auf Linux; Folge-Dry-Run leer | keine 404-Fehler, keine Duplikate |

### 14.6 Abnahmekriterien

Vor dem ersten produktiven Einsatz müssen alle folgenden Punkte erfüllt sein:

- [ ] Alle blockierenden Prüfungen aus Kapitel 16 sind auf dem echten ALL-INKL-Account protokolliert und bestanden.
- [ ] Alle Tests der jeweils freigegebenen Ausbaustufe sind gegen ein Testziel ohne Datenverlust durchgelaufen.
- [ ] Code-Wiederherstellung und (ab Stufe 3) Datensicherungs-Wiederherstellung wurden praktisch durchgeführt und verifiziert.
- [ ] `remoteWorkDir`, `.env` und SQLite-Dateien sind weder über die Kundendomain noch über `<account>.kasserver.com` per HTTP(S) abrufbar.

---

## 15. Bedenken und Anmerkungen

### 15.1 Sicherheit und Datenschutz

- **HTTP-Schutz im Zielverzeichnis liegt in Projektverantwortung:** Dass `.env` oder `data/app.sqlite` beim Deployment ausgeschlossen sind, verhindert **nicht** deren Abruf über den Webserver, falls sie innerhalb von `remotePath` ohne `.htaccess`-Schutz liegen. Jedes Projekt muss sensible Dateien im Webroot zusätzlich per `.htaccess` sperren oder außerhalb des Document-Roots ablegen; `checkConnection` prüft dies stichprobenartig, ersetzt aber keine saubere Serverkonfiguration.
- **`remoteWorkDir` unter `/www/htdocs/<account>/`:** Da `<account>.kasserver.com` häufig auf `/www/htdocs/<account>/` zeigt, ist die Kombination aus `0700`-Verzeichnisrechten auf `backups/`, `data-backups/` und `locks/` sowie `.htaccess` (`Require all denied`) zwingend erforderlich.
- **SQLite bei Live-Traffic:** Auch mit `.backup` und `integrity_check` kann ein Download von einem Server, auf dem PHP zeitgleich schreibt, inkonsistent sein (wird dann beim lokalen `integrity_check` abgefangen) bzw. ein Upload während laufender Requests Transaktionen unterbrechen. Für produktive SQLite-Übertragungen bleibt ein kurzer Wartungsmodus der Anwendung die sicherste Praxis.
- **DSGVO / lokale Kopien:** Heruntergeladene Produktionsdatenbanken und lokale Backups unter `~/.config/vscode-all-inkl-deploy/backups/` enthalten potenziell personenbezogene Daten (FileVault-Verschlüsselung auf dem Mac empfohlen).
- **Reichweite der Serversperre:** Die Sperre koordiniert Instanzen dieser Erweiterung, schützt aber nicht vor gleichzeitigen Änderungen per FTP, KAS-Web-FTP oder manuellem SSH.

### 15.2 Verhalten, das man kennen muss

- **Kein atomares Umschalten:** Trotz `--delay-updates` und `--delete-delay` existiert bei größeren Deployments ein kurzes Zeitfenster, in dem neue und alte PHP-/Asset-Dateien gleichzeitig gelesen werden können.
- **Laufzeitdateien außerhalb von Excludes:** Erzeugt eine Anwendung Caches, Sessions oder temporäre Dateien im Webroot, die weder in `excludes`/`extraExcludes` noch in `dataPaths` stehen, erscheinen diese beim nächsten Deploy in der Löschvorschau (und können beim Server-Backup `rsync`-Code `24` auslösen). Solche Ordner gehören in `extraExcludes`.
- **Erstmaliges Anlegen von Datenverzeichnissen:** Da `dataPaths` beim Code-Deploy ausgeschlossen sind, werden leere Ordner wie `uploads/` samt einer darin liegenden Schutz-`.htaccess` erst durch „Daten übertragen“ oder durch die Anwendung selbst auf dem Server angelegt.
- **Reproduzierbarkeit von Rollbacks bei Build-Projekten:** Ein Code-Rollback baut den älteren Commit lokal neu; für 100 % bytegleiche Sofort-Wiederherstellung der letzten Stände ist „Server wiederherstellen“ schneller und unabhängig von der lokalen Build-Umgebung.

---

## 16. Offene Prüfungen (Stufe 0 vor Implementierungsabschluss)

Die folgenden Punkte werden mit dem echten ALL-INKL-Account getestet (Beispiel-Alias `allinkl-w0123456`):

| Punkt | Prüfschritt | Blockierend |
| --- | --- | --- |
| Passwortlose SSH-Anmeldung | `ssh -o BatchMode=yes allinkl-w0123456 true` | ja |
| `rsync`-Versionen & `--iconv` | lokal `/opt/homebrew/bin/rsync --version` und Testlauf mit `--iconv=utf-8-mac,utf-8` sowie Umlaut-Testdatei gegen Server | ja |
| Verfügbarkeit aller Vorlagen aus 9.2 | `stat -c '%F\|%a\|%s\|%Y'`, `mkdir -m 700`, `rmdir`, `find`, `du -sk`, `rsync --exclude-from=-` in Testordner ausführen | ja |
| Webschutz von `remoteWorkDir` (`0700` + `.htaccess`) | Testdatei in `<remoteWorkDir>/backups/test.txt` ablegen und über Kundendomain sowie `https://w0123456.kasserver.com/_deploy/backups/test.txt` abrufen (erwartet: `403` oder `404`) | ja |
| Webschutz von `.env` & SQLite im Ziel | Abruf per `curl -i` über HTTP(S) prüfen (erwartet: `403` oder `404`) | ja |
| Dateirechte & PHP-Zusammenspiel | mit `--chmod=Du=rwx,Dgo=rx,Fu=rw,Fgo=r` hochgeladene Dateien durch PHP lesen/schreiben; Stammverzeichnis-Modus von `remotePath` mit `stat -c '%a %U:%G'` prüfen | ja |
| SSH-Multiplexing | zwei Folgeaufrufe mit `-o ControlMaster=auto -o ControlPath=/tmp/allinkl-ssh-test/%C -o ControlPersist=60s` testen | nein (Fallback ohne Multiplexing möglich) |
| Speicherplatzkontingent | freies Kontingent im KAS gegen `(Projektgröße ohne dataPaths) × backupRetention` prüfen | ja |
| `sqlite3` auf dem Server | `ssh allinkl-w0123456 'command -v sqlite3'` (Perspektive für serverseitiges Online-Backup in V2) | nein |

---

## 17. Umsetzungsplan

| Stufe | Inhalt | Fertig, wenn |
| --- | --- | --- |
| **0** | Durchführung und Dokumentation aller blockierenden Server-Prüfungen aus Kapitel 16 | alle Blocker aus Kap. 16 bestanden |
| **1** | Extension-Gerüst (TypeScript), Config Manager & Validator (`projects.schema.json`), Project Resolver, Filter Manager, Process Runner (inkl. SSH-Multiplexing), Verbindungs- & Drift-Check, Sperren, Journal, Editor-Vorschau, Deploy mit verifiziertem Code-Backup (`.meta.json`) und Server-Wiederherstellung | T01–T14, T20–T21, T28–T35, T37–T39, T41 bestanden |
| **2** | Build Manager (inkl. `build.envFiles` und Drift-Check für Build-Projekte; bis Stufe 2 werden Projekte mit `build` sauber abgewiesen) | T22, T44 bestanden |
| **3** | Data Transfer Manager & Datensicherungs-Restore inkl. Case-Collision-Prüfung und konsistenter SQLite-Behandlung (`.backup` + `integrity_check`) | T15–T19, T42–T43 bestanden |
| **4** | Git-Workflows: transaktionales „Commit (ohne Deploy)“, „Ship (Commit + Deploy)“, „Code-Rollback“ und `productionBranch`-Prüfung | T23–T27, T36, T40 bestanden |
| **5** | Statusleisten-Feinschliff (Multi-Target-Priorisierung), Paketierung als `.vsix` (`@vscode/vsce`), Endabnahme nach Kapitel 14.6 | alle Abnahmekriterien erfüllt |
