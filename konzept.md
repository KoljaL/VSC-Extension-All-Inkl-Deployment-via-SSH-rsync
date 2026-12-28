# Konzept: VS-Code-Erweiterung für sicheres Deployment auf ALL-INKL

Stand: 28. Dezember 2026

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

Eine lokale VS-Code-Erweiterung deployt mehrere Webprojekte über SSH und `rsync` auf ALL-INKL-Webspace. Alle Projekte stehen in **einer zentralen Konfigurationsdatei**. In den Projekten selbst sind keine Deployment-Skripte nötig. Die Erweiterung ist für einen einzelnen Benutzer gedacht.

**In Version 1 enthalten**

- Deploy ohne Commit, Commit ohne Deploy, Ship (Commit und Deploy).
- Vorschau mit vollständiger Löschliste.
- Backup und Wiederherstellung auf dem Server.
- Code-Rollback auf ältere Commits.
- Bewusste Datenübertragung (Uploads, Datenbankdateien) in beide Richtungen.
- Optionaler Build je Projekt.
- Deployment-Journal und Statusanzeige.

**Nicht in Version 1**

- Umschaltung per Symlink.
- Herunterladen von Code-Dateien vom Server.
- Erweiterte Analyse von Server-Abweichungen.
- Automatische Auswertung von `.gitignore` als Filter.
- Sicherung oder Übertragung von MySQL-Datenbanken.
- Windows und Linux.

---

## 2. Rahmenbedingungen

### 2.1 Umgebung

| Punkt | Stand |
| --- | --- |
| Arbeitsrechner | macOS |
| Hosting | ALL-INKL Webspace Premium |
| Lokale Werkzeuge | `git`, `ssh`, GNU `rsync` 3.x, optional `npm` und `composer` |
| Build | nur bei manchen Projekten |
| Serverdaten | je Projekt verschieden |

### 2.2 Belegte und getestete Voraussetzungen

| Aussage | Grundlage |
| --- | --- |
| SSH gibt es ab dem Tarif Premium, die Aktivierung erfolgt im Hauptaccount. | [ALL-INKL: Aktivierung von SSH](https://all-inkl.com/en/support/tutorials/kas/ssh/file-management/activation-of-ssh-only-possible-in-the-main-account_395.html) |
| `rsync`, `ln`, `mv`, `cp`, `rm`, `mkdir`, `find`, `du`, `tar`, `md5sum`, `sha1sum` sind als SSH-Befehle aufgeführt. `df` und `sha256sum` fehlen in der Liste. | [ALL-INKL: Verwendbare SSH-Befehle](https://all-inkl.com/wichtig/anleitungen/kas/ssh/dateiverwaltung/verwendbare-ssh-befehle_281.html) |
| `rsync` läuft lokal und auf dem Server. | eigener Test (Versionen nicht notiert) |
| Eine Test-Subdomain auf einem Symlink liefert nach dem Umschalten mit `mv -T` den neuen Inhalt. | eigener Test, nur mit statischer HTML-Datei |

Alles, was hier nicht steht, gilt als **ungeprüft**. Die Prüfschritte stehen in Kapitel 16.

---

## 3. Grundprinzipien und Grundsatzentscheidungen

### 3.1 Grundprinzipien

- **Schlanker Wrapper:** Die Erweiterung nutzt `git`, `rsync` und `ssh` und baut keine eigene SSH- oder SFTP-Logik nach.
- **Keine Geheimnisse in der Konfiguration:** Anmeldung nur über SSH-Aliase aus `~/.ssh/config` und den SSH-Agent.
- **Keine lokale Shell:** Prozesse starten über `child_process.execFile` mit Argumentlisten.
- **Keine Serverdienste und keine serverseitigen Skripte:** Auf dem Server laufen nur fest definierte Einzelbefehle.
- **Im Zweifel abbrechen:** Sicherheitskritische Fehler beenden den Vorgang.
- **Production ist streng:** Vorschau und Bestätigung sind immer Pflicht.
- **Daten sind standardmäßig tabu:** Normale Läufe fassen eingetragene Datenpfade nie an.

### 3.2 Grundsatzentscheidungen

| Entscheidung | Begründung |
| --- | --- |
| Deployment direkt in das bestehende Verzeichnis, mit vorherigem Backup | Uploads, Datenbankdateien und `.env` würden in einem neuen Release-Ordner fehlen. Kopieren kann neu geschriebene Daten verlieren. |
| Jeder Lauf arbeitet auf einer unveränderlichen Momentaufnahme | Vorschau und Transfer sehen dieselben Dateien. |
| Explizite Ausschlusslisten statt `.gitignore` | `.gitignore` entspricht nicht der Filtersyntax von `rsync`. |
| Eigener Befehl für Daten | Ein versehentlicher Deploy kann keine Server-Datenbank überschreiben. |
| Nur macOS | Eine Plattform hält Umfang und Tests klein. |

---

## 4. Einrichtung

### 4.1 SSH

```sshconfig
Host allinkl-alpha
  HostName alpha-domain.de
  User ssh-w0123456
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
```

- Die Erweiterung kennt weder Schlüsselpfade noch Benutzernamen.
- Ein Schlüssel mit Passphrase wird mit `ssh-add --apple-use-keychain` im Agent hinterlegt.
- Die erste Verbindung erfolgt von Hand, damit der Host-Key bewusst bestätigt wird. `StrictHostKeyChecking` wird nie deaktiviert.

### 4.2 rsync

macOS liefert je nach Version `openrsync` mit, dem Funktionen fehlen können. Vorgeschrieben ist GNU `rsync` 3.x:

```bash
brew install rsync
/opt/homebrew/bin/rsync --version   # Apple Silicon
/usr/local/bin/rsync --version      # Intel
```

Die Erweiterung nutzt nur den in der Konfiguration eingetragenen absoluten Pfad. `openrsync` und Versionen unter 3.0 werden abgelehnt.

### 4.3 Lokale Ablage

```text
~/.config/vscode-all-inkl-deploy/     (Rechte 0700)
├── projects.json     Konfiguration
├── journal/          ein JSON je Lauf
├── locks/            lokale Sperren
└── backups/          lokale Datensicherungen
```

Der Pfad zur `projects.json` ist über die VS-Code-Einstellung `allInklDeploy.configPath` änderbar.

---

## 5. Konfiguration

### 5.1 Aufbau

- `tools`: Pfade zu den lokalen Programmen.
- `defaults`: Vorgaben für alle Projekte.
- `projects`: je lokalem Ordner ein Eintrag mit Datenpfaden, optionalem Build und einem oder mehreren **Zielen** (etwa Staging und Production).

### 5.2 Beispiel

```json
{
  "version": 1,
  "tools": {
    "rsyncPath": "/opt/homebrew/bin/rsync",
    "gitPath": "/usr/bin/git",
    "sshPath": "/usr/bin/ssh",
    "searchPath": ["/opt/homebrew/bin"]
  },
  "defaults": {
    "remoteBasePattern": "^/www/htdocs/w[0-9]+/.+/$",
    "excludes": [
      ".vscode/", ".gitignore", ".env", ".env.*", "config.local.php",
      "uploads/", "*.sqlite*", ".DS_Store", "._*", "node_modules/", "*.log"
    ],
    "maxDeletesBeforeWarning": 20,
    "maxDeletePreviewInDialog": 15,
    "backupRetention": 5
  },
  "projects": [
    {
      "id": "alpha",
      "name": "Projekt Alpha",
      "localPath": "/Users/name/Sites/projekt-alpha",
      "gitRemote": "git@github.com:name/projekt-alpha.git",
      "extraExcludes": ["cache/"],
      "dataPaths": [
        { "remote": "uploads/" },
        { "remote": "data/app.sqlite", "local": "storage/app.sqlite", "type": "sqlite" },
        { "remote": ".env" }
      ],
      "targets": [
        {
          "id": "prod",
          "environment": "production",
          "sshHostAlias": "allinkl-alpha",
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
          "sshHostAlias": "allinkl-alpha",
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
      "dataPaths": [],
      "build": {
        "commands": [["npm", "ci"], ["npm", "run", "build"]],
        "outputDir": "dist"
      },
      "targets": [
        {
          "id": "prod",
          "environment": "production",
          "sshHostAlias": "allinkl-alpha",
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
        "searchPath": { "type": "array", "items": { "$ref": "#/definitions/absPath" } }
      }
    },
    "defaults": {
      "type": "object",
      "required": ["remoteBasePattern", "excludes"],
      "additionalProperties": false,
      "properties": {
        "remoteBasePattern": { "type": "string", "minLength": 1 },
        "excludes": { "$ref": "#/definitions/excludeList" },
        "maxDeletesBeforeWarning": { "type": "integer", "minimum": 1, "default": 20 },
        "maxDeletePreviewInDialog": { "type": "integer", "minimum": 1, "default": 15 },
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
    "id": { "type": "string", "pattern": "^[a-z0-9][a-z0-9_-]*$" },
    "absPath": { "type": "string", "pattern": "^/" },
    "remoteDir": {
      "type": "string",
      "pattern": "^/(?!.*//)(?!.*/-)(?!.*(^|/)\\.\\.?(/|$))[A-Za-z0-9._/-]+/$"
    },
    "relPath": {
      "type": "string",
      "pattern": "^(?!/)(?!-)(?!.*//)(?!.*/-)(?!.*(^|/)\\.\\.?(/|$))[A-Za-z0-9._/-]+$"
    },
    "excludeList": {
      "type": "array",
      "items": { "type": "string", "pattern": "^(?![+-] )(?![!#;])[^\\r\\n]+$" }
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
      "if": { "required": ["type"], "properties": { "type": { "const": "sqlite" } } },
      "then": {
        "properties": {
          "remote": { "pattern": "[^/]$" },
          "local": { "pattern": "[^/]$" }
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
        "sshHostAlias": { "type": "string", "pattern": "^[A-Za-z0-9][A-Za-z0-9._-]*$" },
        "remotePath": { "$ref": "#/definitions/remoteDir" },
        "remoteWorkDir": { "$ref": "#/definitions/remoteDir" },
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
      "if": { "properties": { "environment": { "const": "production" } } },
      "then": { "properties": { "confirmDeploy": { "const": true } } }
    },
    "project": {
      "type": "object",
      "required": ["id", "name", "localPath", "dataPaths", "targets"],
      "additionalProperties": false,
      "properties": {
        "id": { "$ref": "#/definitions/id" },
        "name": { "type": "string", "minLength": 1 },
        "localPath": { "$ref": "#/definitions/absPath" },
        "gitRemote": { "type": "string", "pattern": "^[^-]" },
        "extraExcludes": { "$ref": "#/definitions/excludeList" },
        "dataPaths": { "type": "array", "items": { "$ref": "#/definitions/dataPath" } },
        "build": {
          "type": "object",
          "required": ["commands", "outputDir"],
          "additionalProperties": false,
          "properties": {
            "commands": {
              "type": "array",
              "minItems": 1,
              "items": { "type": "array", "minItems": 1, "items": { "type": "string" } }
            },
            "outputDir": {
              "type": "string",
              "pattern": "^(?!/)(?!-)(?!.*(^|/)\\.\\.(/|$))[A-Za-z0-9._/-]+$"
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
| `tools.rsyncPath`, `gitPath`, `sshPath` | absolute Pfade zu den Programmen |
| `tools.searchPath` | zusätzliche Verzeichnisse im `PATH` für Build-Befehle |
| `remoteBasePattern` | Muster, dem `remotePath` und `remoteWorkDir` entsprechen müssen |
| `excludes`, `extraExcludes` | globale und zusätzliche projektbezogene Ausschlüsse |
| `maxDeletesBeforeWarning` | ab dieser Zahl hervorgehobene Warnung |
| `maxDeletePreviewInDialog` | Zahl der Pfade im Dialog; die volle Liste steht immer im Ausgabekanal |
| `backupRetention` | Zahl der aufbewahrten Code-Backups und Datensicherungen je Ziel |
| `localPath`, `gitRemote` | Zuordnung zum geöffneten Ordner und Kontrolle von `origin` |
| `dataPaths` | geschützte Serverdaten; Pflichtfeld, auch wenn leer |
| `dataPaths[].remote`, `local` | Pfad unter `remotePath` und unter `localPath`; ohne `local` gelten sie als gleich. Ein Verzeichnis endet auf `/`. |
| `dataPaths[].type` | `sqlite` aktiviert die Behandlung der Begleitdateien |
| `build` | Befehle und Ausgabeverzeichnis |
| `remotePath` | Zielverzeichnis im Web |
| `remoteWorkDir` | Sperren und Backups auf dem Server, außerhalb aller Zielverzeichnisse |
| `confirmDeploy` | `false` ist nur bei Staging erlaubt und überspringt die Bestätigung nur, wenn nichts gelöscht wird |
| `healthCheck` | optionale Prüfung nach dem Deployment |

### 5.5 Prüfungen über das Schema hinaus

Der Config Validator bricht ab, wenn

- Projekt-IDs, Ziel-IDs innerhalb eines Projekts oder `localPath` doppelt vorkommen,
- zwei `remotePath` gleich sind oder ineinander liegen,
- ein `remoteWorkDir` in einem `remotePath` liegt oder einen enthält,
- ein Pfad nicht zu `remoteBasePattern` passt,
- ein Datenpfad über Symlinks aus `localPath` herausführt,
- ein Programmpfad nicht existiert oder ein Build-Befehl mit `-` beginnt.

---

## 6. Ausschlüsse und Datenpfade

### 6.1 Zusammensetzung des Filters

Der Filter eines normalen Laufs ist die Summe aus:

1. `.git` (fest im Code, ohne Schrägstrich, weil `.git` in einem Worktree eine Datei ist),
2. `defaults.excludes`,
3. `project.extraExcludes`,
4. allen Datenpfaden, mit führendem `/` am Wurzelverzeichnis verankert, jeweils `remote` und `local`,
5. bei `sqlite`-Einträgen zusätzlich `-wal`, `-shm` und `-journal`.

Es gibt **nur Ausschlussregeln**. Deshalb spielt die Reihenfolge keine Rolle, und kein Projekt kann etwas wieder einschließen. Der Validator lehnt Muster ab, die `rsync` als Einschlussregel, Kommentar oder Zurücksetzen der Liste deuten würde.

Die Liste wird in eine temporäre Datei geschrieben (`--exclude-from`) und bei jedem Lauf im Ausgabekanal protokolliert. `--delete-excluded` wird nie verwendet. Dadurch sind ausgeschlossene Dateien auch auf dem Server vor Löschung geschützt.

### 6.2 Änderbarkeit

- Alle Listen stehen in der `projects.json` und sind änderbar.
- Projekte ergänzen die globale Liste, heben sie aber nicht auf.
- `vendor/` gehört bewusst **nicht** zu den Vorgaben. Wer es schützen will, trägt es beim Projekt ein.

### 6.3 Verhalten der Muster

| Muster | Wirkung |
| --- | --- |
| `uploads/` | jedes Verzeichnis dieses Namens, in jeder Tiefe |
| `/uploads/` | nur das Verzeichnis direkt im Wurzelverzeichnis |
| `*.sqlite*` | passende Namen in jeder Tiefe |

---

## 7. Befehle und Bedienung

### 7.1 Befehle

| Befehl (`ALL-INKL: …`) | Wirkung | Datenpfade |
| --- | --- | --- |
| Deploy (ohne Commit) | überträgt Arbeitsstand oder letzten Commit | geschützt |
| Commit (ohne Deploy) | committet ausgewählte Dateien | nie vorgeschlagen |
| Ship (Commit + Deploy) | committet und deployt diesen Commit | geschützt |
| Code-Rollback | deployt einen älteren Commit | geschützt |
| Server wiederherstellen | spielt ein Code-Backup zurück | geschützt |
| Daten übertragen | hoch- oder herunterladen | nur angekreuzte |
| Datensicherung zurückspielen | stellt überschriebene Daten wieder her | nur gesicherte |
| Server-Abweichungen prüfen | Vergleich ohne Änderungen | nur lesend |
| Verbindung prüfen | SSH, Pfade, Werkzeugversionen | nur lesend |
| Journal anzeigen | Verlauf und Stand | nur lesend |
| Verwaiste Sperre lösen | nach Prüfung und Warnung | nicht betroffen |
| Unklaren Zustand freigeben | nach eigener Prüfung des Servers | nicht betroffen |
| Konfiguration öffnen | mit Schema-Prüfung | nicht betroffen |

### 7.2 Zielwahl und Bestätigung

- Der geöffnete Ordner muss genau einem `localPath` entsprechen (Vergleich nach `realpath`).
- Hat das Projekt mehrere Ziele, wird bei jeder Aktion gefragt, ohne Vorauswahl.
- Jeder Dialog nennt Projekt, Ziel, Environment und `remotePath`.
- Löschungen werden immer bestätigt.

### 7.3 Statusleiste

| Anzeige | Bedeutung |
| --- | --- |
| `ALL-INKL: Alpha [PROD]` | letzter Lauf erfolgreich |
| `… ROLLBACK a1b2c3d` | älterer Commit ist aktiv |
| `… NICHT COMMITTETER STAND` | der Server enthält nicht versionierte Änderungen |
| `… COMMITTET, NICHT DEPLOYT` | neuer Commit liegt nur lokal |
| `… ZUSTAND UNKLAR` | ein Lauf wurde unterbrochen, weitere sind gesperrt |

### 7.4 Auszug `package.json`

```json
{
  "contributes": {
    "configuration": {
      "title": "ALL-INKL Deploy",
      "properties": {
        "allInklDeploy.configPath": { "type": "string", "default": "" }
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

- **Arbeitsstand:** Kopie des Projektordners in ein temporäres Verzeichnis, ohne `.git` und Datenpfade, bei Build-Projekten auch ohne `node_modules/`.
- **Commit:** `git worktree add --detach <temp> <commit>`.
- **Build:** läuft in der Momentaufnahme, nie im Arbeitsordner. Die Befehle starten mit Argumentlisten. Übertragen wird `outputDir`; `.` bedeutet die ganze Momentaufnahme.
- **Abbruch**, wenn ein Befehl fehlschlägt oder `outputDir` fehlt oder leer ist. Ein leeres Verzeichnis würde sonst zur Löschung des Ziels führen.

### 8.2 Deploy

Ist der Arbeitsordner laut Git sauber, entfällt die Frage nach der Quelle. Sonst wählt der Benutzer zwischen Arbeitsstand (vorausgewählt) und letztem Commit. Von Git ignorierte Dateien gehören auch bei sauberem Ordner zum Arbeitsstand und werden in der Vorschau gekennzeichnet.

| Nr. | Schritt | Bei Fehler |
| --- | --- | --- |
| 1 | Konfiguration, Ordner, `origin`, Werkzeuge und Ziel prüfen | Abbruch, nichts verändert |
| 2 | Lokale Sperre, dann Serversperre setzen; unklaren Zustand prüfen | Abbruch |
| 3 | Momentaufnahme erzeugen, ggf. bauen | Abbruch, aufräumen |
| 4 | Dry-Run; neue, geänderte und gelöschte Dateien anzeigen | Abbruch |
| 5 | Bestätigen | Abbruch ohne Änderung |
| 6 | Journal-Eintrag beginnen, Code-Backup erstellen und prüfen | Abbruch vor jedem Transfer |
| 7 | Dry-Run wiederholen und mit der bestätigten Liste vergleichen | Abweichung: Abbruch, neue Vorschau nötig |
| 8 | Transfer | Zustand „unklar“, Wiederherstellung anbieten |
| 9 | Prüfung per Dry-Run mit Prüfsummen: keine Unterschiede | wie 8 |
| 10 | Health-Check, falls konfiguriert | Warnung, Wiederherstellung anbieten |
| 11 | Journal abschließen, alte Backups entfernen | Warnung |
| 12 | Temporäre Dateien entfernen, Sperren lösen (`finally`) | Hinweis auf verwaiste Sperre |

**Transferbefehl** (in den Schritten 4, 7 und 9 zusätzlich mit `--dry-run`):

```text
<rsync> -rltz -s --checksum --itemize-changes
  --delete-delay --delay-updates
  --chmod=Du=rwx,Dgo=rx,Fu=rw,Fgo=r
  --exclude-from=<filterdatei>
  -e "<ssh> -o BatchMode=yes -o ConnectTimeout=10 -o ServerAliveInterval=15"
  -- <quelle>/ <alias>:<remotePath>
```

`--checksum` ist nötig, weil ein Worktree und ein Build allen Dateien neue Zeitstempel geben. Ohne diese Option würde die Vorschau fast jede Datei als geändert zeigen. `--delay-updates` verkürzt das Zeitfenster mit gemischtem Stand, macht das Deployment aber **nicht** atomar.

**Zusätzlich beim Arbeitsstand**

- Die Vorschau kennzeichnet geänderte, unversionierte und von Git ignorierte Dateien.
- Das Journal vermerkt „nicht committet“.
- Vor dem nächsten Deploy eines Commits wird gewarnt, dass dieser Stand überschrieben wird.

### 8.3 Commit ohne Deploy

1. Abbruch bei laufendem Merge, Rebase oder Konflikten.
2. Gestagte und nicht gestagte Änderungen getrennt anzeigen.
3. **Gibt es bereits Gestagtes:** Angeboten wird nur, genau diesen Stand zu committen, oder abzubrechen.
4. **Ist der Index leer:** Dateien auswählen, dann `git add -A -- <auswahl>`.
5. Dateien aus Datenpfaden werden nie angeboten. Sind sie bereits gestagt, wird abgebrochen. Sind sie versioniert, erscheint eine Warnung.
6. Den Stand des Index festhalten (`git write-tree`), Commit-Nachricht abfragen.
7. Unmittelbar vor dem Commit erneut vergleichen. Bei Abweichung abbrechen.
8. Committen. Hat ein Git-Hook den Inhalt verändert, wird das angezeigt.

Die Erweiterung führt **kein** `git push` aus.

### 8.4 Ship

Ablauf aus 8.3, danach Deploy (8.2) mit genau dem erzeugten Commit. Weitere offene Änderungen werden nicht übertragen. Scheitert der Upload, bleibt der Commit lokal. Statusleiste und Journal zeigen „committet, nicht deployt“.

### 8.5 Code-Rollback

1. Die letzten 20 Commits anzeigen, mit Vermerk aus dem Journal, welche schon deployt waren.
2. Warnung: Datenbankstand und Schema werden nicht zurückgesetzt.
3. Normaler Deploy des gewählten Commits, mit eigener Vorschau, Bestätigung und eigenem Backup.

### 8.6 Server wiederherstellen

1. Backup wählen; vorausgewählt ist das des fehlgeschlagenen Laufs.
2. Sperren setzen, Dry-Run vom Backup zum Ziel anzeigen.
3. Bestätigen.
4. Auf dem Server zurückspielen. Der Filter ist die **Summe** aus dem Filter des damaligen Laufs und dem heutigen. So bleiben auch später eingetragene Datenpfade geschützt.
5. Prüfen, Journal schreiben, Zustand „unklar“ aufheben.

### 8.7 Daten übertragen

Dieser Befehl umgeht den Datenschutz bewusst, **in beide Richtungen**.

1. Ziel und Richtung wählen (lokal → Server oder Server → lokal).
2. Datenpfade ankreuzen. Nichts ist vorausgewählt.
3. Sperren setzen, beide Seiten auflisten.
4. Vorschau mit Größe und Änderungsdatum von Quelle und Ziel.
5. Deutliche Warnung, wenn die Quelle leer, weniger als halb so groß oder älter als das Ziel ist. Fehlt die Quelle, wird abgebrochen.
6. Bestätigen. Beim Überschreiben von Production zusätzlich die Projekt-ID eintippen. Bei SQLite bestätigen, dass die Anwendung gerade nicht schreibt.
7. Zielseite sichern und die Sicherung prüfen.
8. Übertragen, **ohne** Löschen.
9. Prüfen, Journal schreiben, Sperren lösen.

**Regeln**

- Die Freigabe gilt nur für diesen Lauf. Es gibt keinen Schalter, der den Schutz dauerhaft abschaltet.
- Übertragen werden nur eingetragene Datenpfade. Innerhalb dieser Pfade gelten als Ausschluss nur `.git`, `.DS_Store` und `._*`.
- Beim Ziel „lokal“ wird gewarnt, wenn eine Datei in Git versioniert ist.

**SQLite**

- Datenbank, `-wal` und `-journal` werden gemeinsam und immer vollständig übertragen (`--ignore-times`).
- Nach der Sicherung werden am Ziel `-shm` sowie alle Begleitdateien entfernt, die es an der Quelle nicht gibt. Das ist die einzige Löschung bei der Datenübertragung.
- Lokal wird eine temporäre Kopie mit `sqlite3 … "PRAGMA integrity_check;"` geprüft: vor dem Hochladen und nach dem Herunterladen.

### 8.8 Datensicherung zurückspielen

Sicherung wählen, Vorschau, Bestätigung (bei Production mit Projekt-ID). Der aktuelle Stand wird vorher ebenfalls gesichert, damit auch dieser Schritt umkehrbar ist.

### 8.9 Server-Abweichungen prüfen

Wie der Dry-Run aus 8.2 gegen den letzten Commit, ohne jede Änderung. Er zeigt auch Dateien, die nur auf dem Server liegen.

---

## 9. Sicherheitsarchitektur

### 9.1 Pfade und Argumente

- Remote-Pfade enthalten nur `A–Z a–z 0–9 . _ - /`, sind absolut, ohne `..` und ohne Pfadteile, die mit `-` beginnen.
- SSH-Aliase dürfen nicht mit `-` beginnen.
- Vor Pfadargumenten steht `--`, damit nichts als Option gelesen wird.
- Symlinks, die aus der Momentaufnahme herausführen, führen zum Abbruch.
- Temporäre Verzeichnisse entstehen mit `fs.mkdtemp` (Rechte 0700). Beim Start werden verwaiste Reste entfernt und `git worktree prune` ausgeführt.

### 9.2 Erlaubte Remote-Befehle

„Ohne Shell“ gilt nur lokal. Was per `ssh` ankommt, führt auf dem Server eine Shell aus. Deshalb gibt es eine abschließende Liste fester Vorlagen. Eingesetzt werden nur geprüfte Pfade, nie freier Text.

| Zweck | Vorlage |
| --- | --- |
| Verbindung und Version | `true`, `rsync --version` |
| Verzeichnis prüfen | `test -d <pfad>` |
| Arbeitsverzeichnis anlegen | `mkdir -p <pfad>` |
| Sperre setzen | `mkdir <sperre>` |
| Inhaber vermerken und lesen | `mkdir <sperre>/<kennung>`, `find <sperre> -mindepth 1 -maxdepth 1` |
| Sperre lösen | `rm -r <sperre>` |
| Code-Backup, Prüfung, Wiederherstellung | `rsync … --exclude-from=- <quelle> <ziel>` (Filter über die Standardeingabe) |
| Datensicherung | `rsync -a <quelle> <ziel>` |
| Backups auflisten und entfernen | `find <basis> -mindepth 1 -maxdepth 1`, `rm -rf <basis>/<name>` |
| Größe ermitteln | `du -sk <pfad>` |
| SQLite-Begleitdateien entfernen | `rm -f <datei>-wal <datei>-shm <datei>-journal` |

`<kennung>` besteht aus bereinigtem Rechnernamen, Zeitstempel und Lauf-ID. `rm` wird nur unterhalb von `remoteWorkDir` eingesetzt; einzige Ausnahme sind die SQLite-Begleitdateien. Im Zielverzeichnis löscht sonst ausschließlich `rsync`, mit Filter und nach bestätigter Vorschau.

### 9.3 Lokale Sperre

- Datei je Ziel, atomar mit `fs.openSync(pfad, 'wx')`.
- Inhalt: PID, Startzeit des Prozesses, Rechnername, Zufallstoken, Aktion, Zeitpunkt.
- Verwaist ist sie, wenn die PID nicht läuft oder die Startzeit nicht passt. So wird eine wiederverwendete PID erkannt.
- Freigegeben wird nur mit passendem Token.

### 9.4 Serversperre

- `mkdir` in `remoteWorkDir`; gelingt nur einmal.
- Erkennt parallele Läufe von anderen Rechnern mit dieser Erweiterung.
- Wird **nie** automatisch entfernt. Der Befehl „Verwaiste Sperre lösen“ zeigt den Inhaber und verlangt eine Bestätigung.

### 9.5 Unklarer Zustand

Das Journal wird vor der ersten Änderung am Ziel geschrieben. Fehlt der Abschluss, etwa nach einem Absturz, oder scheitert ein Lauf ab Beginn des Transfers, gilt das Ziel als unklar. Deploy, Ship, Rollback und Datenübertragung sind dann gesperrt, bis die Wiederherstellung erfolgt ist oder der Benutzer den Zustand nach eigener Prüfung freigibt.

---

## 10. Backup und Wiederherstellung

```text
<remoteWorkDir>
├── .htaccess                               Require all denied
├── locks/<projekt>-<ziel>.lock/
├── backups/<projekt>-<ziel>/<zeit>-<lauf>/       Code
└── data-backups/<projekt>-<ziel>/<zeit>-<lauf>/  Daten
```

- **Code-Backup:** vollständige Kopie aller Dateien, die der Lauf verwalten darf, erzeugt mit `rsync` auf dem Server. Datenpfade sind nicht enthalten.
- **Datensicherung:** entsteht nur vor einer Datenübertragung oder deren Rücknahme. Lokale Sicherungen liegen unter `~/.config/vscode-all-inkl-deploy/backups/`.
- Ein Backup gilt erst nach der Prüfung per Dry-Run als gültig.
- Schlägt es fehl, auch wegen Speichermangels, wird vor jeder Änderung abgebrochen.
- Aufbewahrt werden die letzten `backupRetention` Stände. Das Backup eines unklaren Laufs wird nie entfernt.

| Situation | Weg zurück |
| --- | --- |
| Fehler oder Abbruch beim Deployment | Server wiederherstellen |
| Neue Version verhält sich falsch | Server wiederherstellen oder Code-Rollback |
| Zurück zu einem früheren Stand | Code-Rollback |
| Daten versehentlich überschrieben | Datensicherung zurückspielen |
| Datenbankschema durch die Anwendung geändert | **kein** Weg in dieser Erweiterung |

---

## 11. Journal und Status

Je Lauf entsteht eine JSON-Datei in `journal/`. Sie wird bei jeder Phase atomar neu geschrieben (temporäre Datei, `fsync`, `rename`).

```json
{
  "runId": "20261228T101500Z-7f3a",
  "projectId": "alpha",
  "targetId": "prod",
  "environment": "production",
  "action": "deploy",
  "source": { "commit": "a1b2c3d", "uncommitted": true },
  "phase": "finished",
  "result": "success",
  "startedAt": "2026-12-28T10:15:00Z",
  "finishedAt": "2026-12-28T10:16:12Z",
  "transferred": ["index.php"],
  "deleted": [],
  "error": null,
  "restorePoint": "backups/alpha-prod/20261228T101500Z-7f3a/"
}
```

Der Status in der Statusleiste wird allein aus dem Journal und dem Git-Stand abgeleitet. Es gibt keine zweite Statusdatei. Das Journal enthält keine Dateiinhalte und keine Geheimnisse.

---

## 12. Module

| Modul | Aufgabe (Eingabe → Ausgabe) | Prüfungen und Fehlerverhalten |
| --- | --- | --- |
| Config Manager | Datei → zusammengeführte Konfiguration | unlesbare Datei: Abbruch |
| Config Validator | Konfiguration → gültig oder Fehlerliste | Schema und Regeln aus 5.5; jeder Fehler sperrt alle Aktionen |
| Project Resolver | Arbeitsordner → Projekt und Ziel | `realpath`, `origin`; Mehrdeutigkeit: Abbruch |
| Safety Manager | Aktion und Ziel → Freigabe | Sperren, unklarer Zustand, Bestätigungen |
| Filter Manager | Konfiguration → Filterdatei | verankerte Datenpfade, verbotene Präfixe |
| Process Runner | Programm und Argumente → Ausgabe und Exit-Code | nur `execFile`; Zeitlimit und Abbruch; Exit-Code ≠ 0 ist ein Fehler |
| Git Manager | Ordner → Status, Commit, Worktree | Index-Vergleich, Aufräumen der Worktrees |
| Build Manager | Momentaufnahme → Ausgabeverzeichnis | Fehler oder leeres Ergebnis: Abbruch |
| Deployment Manager | Quelle und Ziel → Deployment-Ergebnis | Reihenfolge aus 8.2 |
| Data Transfer Manager | Datenpfade und Richtung → Ergebnis | Warnungen, Sicherung, SQLite-Regeln |
| Backup Manager | Ziel → Backup, Wiederherstellung | Vollständigkeit; löscht nur in `remoteWorkDir` |
| State Store / Journal | Ereignisse → Verlauf und Status | atomares Schreiben; defekter Eintrag gilt als unklar |
| Commands und UI | Benutzeraktion → Aufrufe und Dialoge | keine Aktion ohne Safety Manager |

Abhängigkeiten laufen in eine Richtung: Commands → Deployment und Data Transfer Manager → Safety, Filter, Git, Build, Backup, Journal → Process Runner.

---

## 13. Fehlerbehandlung

- Jeder Fehler nennt Schritt, Befehl, Exit-Code und den Stand des Servers (unverändert oder unklar).
- Es gibt keine automatischen Wiederholungen bei ändernden Befehlen.
- Die Wiederherstellung wird angeboten, aber nie ohne Bestätigung ausgeführt.
- Ein abgebrochener Upload wird nie als deployt angezeigt.
- Der Ausgabekanal „ALL-INKL Deploy“ enthält Befehle, Filterliste und vollständige `rsync`-Ausgabe.

---

## 14. Testplan und Abnahme

Alle Tests laufen zuerst gegen ein Testziel ohne echte Daten.

### 14.1 Konfiguration und Zuordnung

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T01 | falscher Ordner geöffnet | Meldung „kein Projekt“ | keine Verbindung |
| T02 | `origin` weicht ab | Abbruch mit beiden Werten | nichts übertragen |
| T03 | unbekannter SSH-Alias | Verbindungsfehler | nichts verändert |
| T04 | `remotePath` mit `..`, Leerzeichen oder `;` | Validierungsfehler | kein Befehl wird gebaut |
| T05 | überlappende Ziele oder Arbeitsverzeichnis im Ziel | Validierungsfehler | alle Aktionen gesperrt |
| T06 | Exclude `+ uploads/` oder `!` | Validierungsfehler | Schutz bleibt bestehen |
| T07 | Staging und Production je Projekt | Zielwahl ohne Vorauswahl | keine Verwechslung ohne Zutun |
| T08 | `dataPaths` fehlt | Validierungsfehler | kein Lauf ohne Entscheidung |

### 14.2 Schutz und Löschungen

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T09 | verschachtelte `uploads/` und `.sqlite` auf dem Server | nicht in der Änderungsliste | bytegleich erhalten |
| T10 | Server-Datenbank gefüllt, lokale leer | Deploy ignoriert beide | Server-Datenbank unverändert |
| T11 | `app.db` mit `-wal` als `sqlite` eingetragen | alle Begleitdateien geschützt | keine Löschung |
| T12 | nicht eingetragenes Datenverzeichnis auf dem Server | erscheint in der Löschliste mit Warnung | keine Löschung ohne Bestätigung |
| T13 | 500 Löschungen | Warnung, Gesamtzahl, volle Liste im Ausgabekanal | Abbruch jederzeit möglich |
| T14 | `vendor/` nur auf dem Server | erscheint in der Löschliste | Bestätigung nötig |

### 14.3 Datenübertragung

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T15 | leere lokale Datenbank hochladen | Warnung, bei Production Projekt-ID | Sicherung vorhanden |
| T16 | Herunterladen über lokale Daten | Vorschau mit Größen und Daten | lokale Sicherung vorhanden |
| T17 | Verbindung bricht während der Übertragung ab | Zustand unklar | Sicherung lässt sich zurückspielen |
| T18 | alte `-wal` am Ziel | wird nach der Sicherung entfernt | keine Vermischung mit dem alten Stand |
| T19 | normaler Deploy danach | Datenpfade wieder ausgeschlossen | Freigabe war einmalig |

### 14.4 Deploy, Build und Git

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T20 | unversionierte Dateien | in der Vorschau gekennzeichnet | bewusste Entscheidung |
| T21 | Server ändert sich nach der Vorschau | Abbruch in Schritt 7 | nichts übertragen |
| T22 | Build scheitert oder Ausgabe ist leer | Abbruch | Ziel unverändert |
| T23 | bereits gestagte Änderungen | nur dieser Stand oder Abbruch | nichts Ungewolltes im Commit |
| T24 | Dateien ändern sich während Ship | Index-Vergleich, ggf. Abbruch | Commit entspricht der Anzeige |
| T25 | Upload scheitert nach Commit | „committet, nicht deployt“ | kein falscher Erfolg |
| T26 | Commit ohne Deploy, danach weitere Änderungen | „letzter Commit“ wählbar | offene Änderungen bleiben lokal |
| T27 | Commit-Deploy nach nicht committetem Stand | Warnung | kein stilles Überschreiben |

### 14.5 Abbruch, Parallelität, Wiederherstellung

| Nr. | Ausgangssituation | Erwartetes Verhalten | Sicherheitsergebnis |
| --- | --- | --- | --- |
| T28 | SSH bricht beim Transfer ab | Zustand unklar, Wiederherstellung angeboten | weitere Läufe gesperrt |
| T29 | Benutzer bricht den Transfer ab | wie T28 | wie T28 |
| T30 | VS Code stürzt ab | beim Start: unklarer Zustand, verwaiste Sperre | nichts läuft automatisch weiter |
| T31 | zwei VS-Code-Fenster | zweiter Lauf abgelehnt | nur ein Schreiber |
| T32 | zwei Rechner | Serversperre greift | nur ein Schreiber |
| T33 | zu wenig Speicher für das Backup | Abbruch vor dem Transfer | Ziel unverändert |
| T34 | Arbeitsverzeichnis im Webverzeichnis eingetragen | Validierungsfehler | keine öffentlichen Backups |
| T35 | neue Uploads seit dem Backup, dann Wiederherstellung | Uploads bleiben | kein Datenverlust |
| T36 | Rollback nach Schemaänderung | Warnhinweis | Datenbank wird nicht angefasst |
| T37 | `openrsync` konfiguriert | Abbruch mit Installationshinweis | kein Lauf |
| T38 | Dateinamen mit Umlauten, geänderte Groß-/Kleinschreibung | Vorschau und Ergebnis stimmen überein | keine Duplikate, kein Verlust |

### 14.6 Abnahmekriterien

Die Erweiterung darf erst produktiv eingesetzt werden, wenn

- [ ] alle Tests der freigegebenen Stufen auf einem Testziel bestanden sind,
- [ ] T09 bis T19 und T28 bis T35, soweit die Stufe sie enthält, ohne jeden Datenverlust liefen,
- [ ] eine Wiederherstellung des Codes (und ab Stufe 3 der Daten) praktisch geübt wurde,
- [ ] Vorschau und tatsächliche Änderungen übereinstimmen,
- [ ] Arbeitsverzeichnis, `.env` und Datenbankdateien per HTTP nicht abrufbar sind,
- [ ] die blockierenden Punkte aus Kapitel 16 geklärt sind.

---

## 15. Bedenken und Anmerkungen

### 15.1 Sicherheit und Daten

- **Dateien im Webverzeichnis können abrufbar sein.** `.env`, SQLite-Dateien und Backups dürfen nicht per HTTP erreichbar sein. Das Ausschließen beim Deployment schützt davor **nicht**; dafür braucht es `.htaccess`-Regeln oder eine Ablage außerhalb.
- **Ort der Backups.** Möglicherweise zeigt eine Domain oder die `kasserver.com`-Adresse auf das Hauptverzeichnis des Accounts. Dann läge `_deploy/` im Web. Das ist ungeprüft und vor dem ersten Lauf zu testen.
- **SQLite im laufenden Betrieb.** Eine Kopie während eines Schreibzugriffs kann beschädigt sein. Am sichersten ist ein Wartungsmodus. Das Häkchen im Dialog verhindert nichts, es erinnert nur.
- **Personenbezogene Daten.** Eine heruntergeladene Production-Datenbank und lokale Sicherungen liegen dann auf dem Rechner. Datenschutzpflichten gelten dort weiter.
- **Die Serversperre ist begrenzt.** Sie wirkt nicht gegen FTP, den Dateimanager oder andere Werkzeuge.

### 15.2 Verhalten, das überraschen kann

- **Kein atomares Deployment.** Während des Transfers kann die Website kurz alte und neue Dateien mischen.
- **Zur Laufzeit erzeugte Dateien** außerhalb der Datenpfade und Ausschlüsse (Cache, Sitzungen, Protokolle) erscheinen als zu löschen.
- **`uploads/` wirkt in jeder Tiefe.** Auch ein Code-Ordner dieses Namens, etwa in einer Bibliothek, wird nicht übertragen.
- **Datenverzeichnisse entstehen nicht automatisch.** Auch eine `.htaccess` darin kommt nur per Datenübertragung auf den Server.
- **`vendor/` bei Commit-Deploys.** Ohne Build-Eintrag enthält ein Commit meist kein `vendor/`. Das Verzeichnis steht dann in der Löschliste und gehört in `extraExcludes`.
- **Nicht committete Stände** lassen sich nicht über Git wiederholen. Nur das Server-Backup sichert, was vorher da war.

### 15.3 Build

- Ein Rollback baut den alten Commit neu. Trotz Lockfiles kann das Ergebnis abweichen.
- Build-Befehle führen Projektcode und Abhängigkeiten mit den Rechten des Benutzers aus. npm-Skripte nutzen selbst eine Shell.
- Braucht ein Build eine nicht versionierte `.env`, ist das in Version 1 **nicht** gelöst.
- Git-Submodule werden in Version 1 nicht unterstützt.

### 15.4 Aufwand

„Schlank“ ist dieses Konzept nur im Vergleich zu einem großen Deployment-System. Sperren, Journal, Backups, Datenübertragung und Build sind erhebliche Arbeit mit hohem Testaufwand. Stufe 1 sollte für sich nutzbar sein. Wer nur Vorschau und Bestätigung braucht, kommt auch mit einem Skript und VS-Code-Tasks aus.

---

## 16. Offene Prüfungen

„Blockierend“ heißt: vor dem produktiven Einsatz klären. Die Befehle nutzen den Beispiel-Alias `allinkl-alpha`.

| Punkt | Prüfschritt | Blockierend |
| --- | --- | --- |
| Anmeldung per SSH-Schlüssel | `ssh -o BatchMode=yes allinkl-alpha true` | ja |
| rsync-Versionen | lokal und `ssh allinkl-alpha rsync --version` | ja |
| Pfadformat | `ssh allinkl-alpha pwd` | ja |
| Befehle vorhanden | jede Vorlage aus 9.2 an einem Testordner ausführen | ja |
| Arbeitsverzeichnis nicht im Web | Testdatei ablegen, über alle Domains und die `kasserver.com`-Adresse abrufen; erwartet 403 oder 404 | ja |
| `.env` und Datenbank nicht abrufbar | URL im Browser aufrufen; erwartet 403 oder 404 | ja |
| Rechte und Eigentümer | per rsync hochgeladene Datei durch PHP ändern lassen; von PHP erzeugte Datei per SSH ändern | ja |
| Speicherplatz | Kontingent im KAS ablesen, `du -sh` je Projekt, mal `backupRetention` rechnen | ja |
| `sqlite3` auf dem Server | `ssh allinkl-alpha 'command -v sqlite3'` | nein |
| Health-Check erreichbar | URL mit `curl -i` aufrufen | nein |
| PHP nach Symlink-Wechsel | nur für eine spätere Ausbaustufe | nein |

Ist `sqlite3` auf dem Server vorhanden, kann eine spätere Version damit konsistente Kopien einer laufenden Datenbank erzeugen.

---

## 17. Umsetzungsplan

| Stufe | Inhalt | Fertig, wenn |
| --- | --- | --- |
| 0 | offene Prüfungen aus Kapitel 16 | blockierende Punkte geklärt |
| 1 | Projekt-Gerüst (`yo code`, TypeScript), Konfiguration, Validierung, Filter, Verbindungsprüfung, Abweichungsprüfung, Sperren, Journal, Deploy mit Backup, Wiederherstellung | zugehörige Tests bestanden |
| 2 | Build (bis dahin werden Projekte mit `build` abgelehnt) | T22 bestanden |
| 3 | Datenübertragung und Zurückspielen | T15 bis T19 bestanden |
| 4 | Commit ohne Deploy, Ship, Code-Rollback | T23 bis T27 und T36 bestanden |
| 5 | Statusleiste verfeinern, Paket mit `vsce package`, lokale Installation als `.vsix` | Abnahmekriterien erfüllt |
