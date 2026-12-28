# ALL-INKL Deploy (VS-Code-Erweiterung)

Sicheres, zentral konfiguriertes Deployment mehrerer Webprojekte unter **macOS** über **SSH** und **GNU `rsync`** auf **ALL-INKL-Webspace** (ab Tarif Premium).

Die Erweiterung verwaltet sämtliche Projekte in einer einzigen lokalen Konfigurationsdatei außerhalb der Projekt-Repositories. In den Projekten selbst sind weder Deployment-Skripte noch Server-Zugangsdaten erforderlich. Persistente Serverdaten wie `uploads/`, `.env` oder SQLite-Datenbanken sind bei normalen Code-Deployments standardmäßig geschützt und können nur über einen eigenen, mehrfach abgesicherten Befehl übertragen werden.

---

## Funktionsübersicht

- **Zentrale Multi-Projekt-Verwaltung:** Eine `projects.json` für beliebig viele lokale Projekte und Ziele (z. B. `staging` und `production`).
- **Zero-Secret-Architektur:** Keine Passwörter, Benutzernamen oder Schlüsselpfade in der Konfiguration – Anmeldung ausschließlich über SSH-Host-Aliase aus `~/.ssh/config` und den macOS-SSH-Agent.
- **Drei Git-/Deploy-Workflows:**
  - **Deploy (ohne Commit):** Überträgt wahlweise den lokalen Arbeitsstand oder den letzten Git-Commit (`HEAD`).
  - **Commit (ohne Deploy):** Erstellt einen geprüften lokalen Git-Commit unter Ausschluss aller Datenpfade.
  - **Ship (Commit + Deploy):** Committet ausgewählte Änderungen und deployt exakt diesen Commit aus einer sauberen Momentaufnahme.
- **Durchsuchbare Editor-Vorschau:** Zeigt vor jeder Änderung alle neuen, geänderten, Git-ignorierten und zu löschenden Dateien vollständig in einem schreibgeschützten VS-Code-Vorschau-Tab.
- **Verifizierte Server-Backups & Rollback:** Erstellt vor jedem Deployment ein per Prüfsumme kontrolliertes Backup auf dem Server; unterstützt sowohl direkte Server-Wiederherstellung als auch Git-basierten Code-Rollback.
- **Geschützte Datenübertragung & SQLite-Sicherheit:** Separater Befehl für `uploads/`, `.env` und SQLite-Datenbanken (Upload & Download) inklusive vorheriger Datensicherung, Größen-/Alterswarnung, Case-Collision-Prüfung, lokalem `sqlite3 .backup`-Snapshot und `PRAGMA integrity_check`.
- **Optionaler Snapshot-Build:** Führt Build-Schritte (z. B. `npm ci` + `npm run build` oder `composer install`) isoliert in einer temporären Kopie aus – niemals im offenen Arbeitsordner.
- **Sperren, Journal & Statusleiste:** Lokale und serverseitige Sperren verhindern parallele Läufe; ein atomares JSON-Journal steuert die Statusleiste und blockiert Folgeläufe bei unklarem Serverzustand (`ZUSTAND UNKLAR`).

---

## Befehle in VS Code

Alle Befehle sind über die Befehlspalette (`Cmd+Shift+P`) unter dem Präfix `ALL-INKL:` erreichbar:

| Befehl | Beschreibung |
| --- | --- |
| `ALL-INKL: Deploy (ohne Commit)` | Überträgt Arbeitsstand oder `HEAD`-Commit nach Vorschau und Backup auf das gewählte Ziel. |
| `ALL-INKL: Commit (ohne Deploy)` | Committet ausgewählte Code-Dateien lokal (`dataPaths` sind gesperrt, kein `git push`). |
| `ALL-INKL: Ship (Commit + Deploy)` | Erstellt einen lokalen Commit und deployt anschließend genau diesen Stand. |
| `ALL-INKL: Code-Rollback` | Deployt einen älteren Git-Commit aus den letzten 20 Commits (Datenbank bleibt unberührt). |
| `ALL-INKL: Server wiederherstellen` | Spielt ein verifiziertes Code-Backup direkt auf dem Server zurück. |
| `ALL-INKL: Daten übertragen` | Lädt ausgewählte `dataPaths` gezielt hoch oder herunter (mit Sicherung der Zielseite). |
| `ALL-INKL: Datensicherung zurückspielen` | Stellt eine zuvor angelegte Server- oder lokale Datensicherung wieder her. |
| `ALL-INKL: Server-Abweichungen prüfen` | Vergleicht `HEAD` (ggf. inkl. Build) per Dry-Run rein lesend mit dem Server. |
| `ALL-INKL: Verbindung prüfen` | Prüft SSH-Alias, `rsync`/`iconv`, Pfade sowie den Webschutz (`0700`/`.htaccess`) von `remoteWorkDir`. |
| `ALL-INKL: Journal anzeigen` | Öffnet die Historie vergangener Läufe und den aktuellen Zielstatus. |
| `ALL-INKL: Verwaiste Sperre lösen` | Entfernt eine hängengebliebene lokale oder serverseitige Sperre nach Inhaberprüfung. |
| `ALL-INKL: Unklaren Zustand freigeben` | Hebt die Schutzsperre nach manueller Kontrolle des Servers auf. |
| `ALL-INKL: Konfiguration öffnen` | Öffnet die zentrale `projects.json` mit aktiver JSON-Schema-Validierung. |

---

## Voraussetzungen & Einrichtung

### 1. Lokale Werkzeuge auf macOS

macOS liefert standardmäßig `openrsync` unter `/usr/bin/rsync` aus. Für `--delete-delay` und die korrekte Umlaut-Konvertierung (`--iconv=utf-8-mac,utf-8`) wird **GNU `rsync` ≥ 3.1** benötigt:

```bash
brew install rsync
/opt/homebrew/bin/rsync --version   # Apple Silicon
/usr/local/bin/rsync --version      # Intel
```

Zusätzlich werden `/usr/bin/git`, `/usr/bin/ssh` und `/usr/bin/sqlite3` (auf macOS vorinstalliert) verwendet.

### 2. SSH-Zugang (`~/.ssh/config`)

Trage deinen ALL-INKL-SSH-Zugang (verfügbar ab Tarif **ALL-INKL Premium**, aktiviert im Hauptaccount) in `~/.ssh/config` ein. Nutze als `HostName` am besten die direkte Serveradresse `<account>.kasserver.com`, damit CDN-/Proxy-Dienste (wie Cloudflare) oder DNS-Umzüge die SSH-Verbindung nicht stören:

```sshconfig
Host allinkl-w0123456
  HostName w0123456.kasserver.com
  User ssh-w0123456
  IdentityFile ~/.ssh/id_ed25519_allinkl
  IdentitiesOnly yes
```

Hinterlege die Passphrase im macOS-Schlüsselbund und bestätige einmalig den Host-Key:

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_allinkl
ssh allinkl-w0123456 true
```

### 3. Lokales Konfigurationsverzeichnis

Standardmäßig legt die Erweiterung Konfiguration, Journale, Sperren und lokale Datensicherungen hier ab:

```text
~/.config/vscode-all-inkl-deploy/          (Rechte 0700)
├── projects.json                          zentrale Projektkonfiguration
├── journal/<projekt>/<ziel>/              Lauf-Protokolle (JSON)
├── locks/<projekt>/<ziel>.lock            lokale Prozesssperren
└── backups/<projekt>/<ziel>/              lokale Datensicherungen
```

---

## Dokumentation der Konfiguration (`projects.json`)

### Hauptbereiche

| Bereich | Pflicht | Beschreibung |
| --- | --- | --- |
| `version` | ja | Formatversion der Konfigurationsdatei (aktuell `1`). |
| `tools` | ja | Absolute Pfade zu `rsyncPath` (Pflicht), optional `gitPath`, `sshPath`, `sqlite3Path` und `searchPath` (zusätzliche `PATH`-Ordner für Builds und Git-Hooks). |
| `defaults` | ja | Globale Vorgaben für alle Projekte (`remoteBasePattern`, `excludes`, `chmod`, `maxDeletesBeforeWarning`, `backupRetention`). |
| `projects` | ja | Liste der verwalteten Projekte (mindestens ein Projekt). |

### Projekt-Felder (`projects[]`)

| Feld | Pflicht | Beschreibung |
| --- | --- | --- |
| `id` | ja | Eindeutige Kennung (`a-z`, `0-9`, `_`, `-`), z. B. `"corporate-site"`. |
| `name` | ja | Anzeigename in Statusleiste, Vorschau und Auswahldialogen. |
| `localPath` | ja | Absoluter Pfad zum lokalen Projektordner auf dem Mac. |
| `gitRemote` | nein | Erwartete `origin`-URL; weicht das geöffnete Repo ab, bricht der Lauf ab. |
| `productionBranch` | nein | Erwarteter Git-Branch für Production-Deploys (z. B. `"main"`). |
| `extraExcludes` | nein | Zusätzliche projektspezifische `rsync`-Ausschlussmuster (ergänzen `defaults.excludes`). |
| `dataPaths` | ja | Geschützte Datenpfade auf Server und Mac. Darf `[]` sein, muss aber bewusst angegeben werden. |
| `build` | nein | Optionale Build-Konfiguration (`commands`, `outputDir`, `envFiles`). |
| `targets` | ja | Mindestens ein Deployment-Ziel (`staging` oder `production`). |

### Datenpfade (`dataPaths[]`)

Normale Code-Deployments fassen Einträge in `dataPaths` **niemals** an – sie werden weder überschrieben noch gelöscht.

- `remote` *(Pflicht)*: Relativer Pfad unterhalb von `remotePath`. **Wichtig:** Verzeichnisse müssen mit `/` enden (z. B. `"uploads/"`), Einzeldateien ohne `/` (z. B. `".env"` oder `"data/app.sqlite"`).
- `local` *(optional)*: Abweichender relativer Pfad unterhalb von `localPath`. Fehlt `local`, gilt derselbe relative Pfad wie `remote`.
- `type` *(optional)*: `"files"` (Standard) oder `"sqlite"`. Bei `"sqlite"` schützt die Erweiterung automatisch auch `-wal`, `-shm` und `-journal`, erzeugt beim Upload per `sqlite3 .backup` eine konsistente Datei und prüft beim Download vorab `PRAGMA integrity_check`.

### Ziele (`targets[]`)

| Feld | Pflicht | Beschreibung |
| --- | --- | --- |
| `id` | ja | Ziel-Kennung innerhalb des Projekts, z. B. `"prod"` oder `"staging"`. |
| `environment` | ja | `"production"` oder `"staging"`. Auf `"production"` ist `confirmDeploy` immer `true`. |
| `sshHostAlias` | ja | Host-Eintrag aus `~/.ssh/config` (z. B. `"allinkl-w0123456"`). |
| `remotePath` | ja | Absoluter Zielpfad auf dem Server mit abschließendem `/` (muss zu `remoteBasePattern` passen). |
| `remoteWorkDir` | ja | Absoluter Pfad für Sperren und Backups auf dem Server (außerhalb aller `remotePath`-Ordner; wird automatisch mit `0700` und `.htaccess` geschützt). |
| `chmod` | nein | Überschreibt `defaults.chmod` für dieses Ziel (z. B. wenn ausführbare Skripte benötigt werden). |
| `confirmDeploy` | nein | Nur bei `"staging"` auf `false` setzbar: überspringt die Bestätigung nur dann, wenn keinerlei Löschungen oder Warnungen vorliegen. |
| `healthCheck` | nein | Optionale HTTP(S)-Prüfung nach dem Transfer (`url`, optional `expectedBodyContains`, `timeoutMs`). |

### Ausschlussregeln (`excludes` & `extraExcludes`)

- Es sind **ausschließlich Ausschlussmuster** erlaubt. Einschlusspräfixe (`+ `, `+_`), Listen-Resets (`!`) und Kommentare (`#`, `;`) lehnt der Validator ab.
- Ein Muster ohne führenden Schrägstrich (z. B. `"uploads/"` oder `"*.log"`) wirkt in **jeder Verzeichnistiefe**.
- Ein Muster mit führendem Schrägstrich (z. B. `"/cache/"`) wirkt **nur im Wurzelverzeichnis** des Ziels.
- `vendor/` ist bewusst **nicht** global ausgeschlossen: Wird `vendor/` lokal verwaltet oder im Snapshot gebaut, wird es regulär mitdeployt; liegt `vendor/` nur auf dem Server, gehört `"vendor/"` in `extraExcludes`.

---

## Beispiele für Konfigurationsdateien (JSON)

### Beispiel 1: Minimale Konfiguration (Statische Website / einfaches PHP-Projekt)

Geeignet für eine klassische Website ohne Build-Schritt und ohne Datenbankdateien, aber mit geschützter `.env` auf dem Server (`~/.config/vscode-all-inkl-deploy/projects.json`):

```json
{
  "version": 1,
  "tools": {
    "rsyncPath": "/opt/homebrew/bin/rsync"
  },
  "defaults": {
    "remoteBasePattern": "^/www/htdocs/w[0-9]+/.+/$",
    "excludes": [
      ".vscode/",
      ".gitignore",
      ".env",
      ".env.*",
      ".DS_Store",
      "._*",
      "*.log"
    ]
  },
  "projects": [
    {
      "id": "visitenkarte",
      "name": "Firmen-Website",
      "localPath": "/Users/max/Sites/firmen-website",
      "productionBranch": "main",
      "dataPaths": [
        { "remote": ".env" }
      ],
      "targets": [
        {
          "id": "prod",
          "environment": "production",
          "sshHostAlias": "allinkl-w0123456",
          "remotePath": "/www/htdocs/w0123456/beispiel-firma.de/",
          "remoteWorkDir": "/www/htdocs/w0123456/_deploy/"
        }
      ]
    }
  ]
}
```

---

### Beispiel 2: PHP-/CMS-Projekt mit SQLite, Uploads, Staging & Production

Typisches Setup für ein PHP-Projekt (z. B. Kirby, Slim, Laravel/Symfony mit SQLite oder eigenes Backend) mit unterschiedlichen Pfaden für die lokale und serverseitige SQLite-Datenbank sowie automatischem Health-Check:

```json
{
  "version": 1,
  "tools": {
    "rsyncPath": "/opt/homebrew/bin/rsync",
    "gitPath": "/usr/bin/git",
    "sshPath": "/usr/bin/ssh",
    "sqlite3Path": "/usr/bin/sqlite3",
    "searchPath": ["/opt/homebrew/bin"]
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
      ".DS_Store",
      "._*",
      "node_modules/",
      "*.log"
    ],
    "maxDeletesBeforeWarning": 25,
    "backupRetention": 7
  },
  "projects": [
    {
      "id": "kundenportal",
      "name": "Kundenportal",
      "localPath": "/Users/max/Sites/kundenportal",
      "gitRemote": "git@github.com:max/kundenportal.git",
      "productionBranch": "main",
      "extraExcludes": [
        "storage/cache/",
        "storage/sessions/",
        "tests/",
        "phpunit.xml"
      ],
      "dataPaths": [
        {
          "remote": "public/uploads/",
          "local": "public/uploads/",
          "type": "files"
        },
        {
          "remote": "storage/database/prod.sqlite",
          "local": "storage/database/dev.sqlite",
          "type": "sqlite"
        },
        {
          "remote": ".env"
        }
      ],
      "targets": [
        {
          "id": "staging",
          "environment": "staging",
          "sshHostAlias": "allinkl-w0123456",
          "remotePath": "/www/htdocs/w0123456/staging.kundenportal.de/",
          "remoteWorkDir": "/www/htdocs/w0123456/_deploy/",
          "confirmDeploy": false,
          "healthCheck": {
            "url": "https://staging.kundenportal.de/health.php",
            "expectedBodyContains": "status:ok",
            "timeoutMs": 5000
          }
        },
        {
          "id": "prod",
          "environment": "production",
          "sshHostAlias": "allinkl-w0123456",
          "remotePath": "/www/htdocs/w0123456/kundenportal.de/",
          "remoteWorkDir": "/www/htdocs/w0123456/_deploy/",
          "confirmDeploy": true,
          "healthCheck": {
            "url": "https://kundenportal.de/health.php",
            "expectedBodyContains": "status:ok",
            "timeoutMs": 5000
          }
        }
      ]
    }
  ]
}
```

---

### Beispiel 3: Multi-Projekt-Setup inkl. Frontend-Build (`Vite` / `Astro` / Static Build)

Kombiniert ein Frontend-Build-Projekt (`outputDir: "dist"`, lokale `.env.production` wird für den Build in die temporäre Momentaufnahme kopiert, aber nicht veröffentlicht) und ein Full-Stack-Projekt mit Composer-Build (`outputDir: "."`):

```json
{
  "version": 1,
  "tools": {
    "rsyncPath": "/opt/homebrew/bin/rsync",
    "gitPath": "/usr/bin/git",
    "sshPath": "/usr/bin/ssh",
    "sqlite3Path": "/usr/bin/sqlite3",
    "searchPath": [
      "/opt/homebrew/bin",
      "/usr/local/bin"
    ]
  },
  "defaults": {
    "remoteBasePattern": "^/www/htdocs/w[0-9]+/.+/$",
    "chmod": "Du=rwx,Dgo=rx,Fu=rw,Fgo=r",
    "excludes": [
      ".vscode/",
      ".gitignore",
      ".env",
      ".env.*",
      ".DS_Store",
      "._*",
      "node_modules/",
      "*.sqlite*",
      "*.log"
    ],
    "maxDeletesBeforeWarning": 20,
    "backupRetention": 5
  },
  "projects": [
    {
      "id": "marketing-spa",
      "name": "Marketing Frontend",
      "localPath": "/Users/max/Sites/marketing-spa",
      "gitRemote": "git@github.com:max/marketing-spa.git",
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
          "remotePath": "/www/htdocs/w0123456/marketing-beispiel.de/",
          "remoteWorkDir": "/www/htdocs/w0123456/_deploy/",
          "healthCheck": {
            "url": "https://marketing-beispiel.de/",
            "expectedBodyContains": "<!doctype html>",
            "timeoutMs": 5000
          }
        }
      ]
    },
    {
      "id": "api-service",
      "name": "PHP API Service",
      "localPath": "/Users/max/Sites/api-service",
      "gitRemote": "git@github.com:max/api-service.git",
      "productionBranch": "main",
      "extraExcludes": [
        "composer.json",
        "composer.lock",
        "tests/",
        "var/cache/"
      ],
      "dataPaths": [
        { "remote": ".env" },
        { "remote": "var/data/api.sqlite", "type": "sqlite" }
      ],
      "build": {
        "commands": [
          ["composer", "install", "--no-dev", "--optimize-autoloader", "--no-interaction"]
        ],
        "outputDir": "."
      },
      "targets": [
        {
          "id": "prod",
          "environment": "production",
          "sshHostAlias": "allinkl-w0987654",
          "remotePath": "/www/htdocs/w0987654/api.beispiel.de/",
          "remoteWorkDir": "/www/htdocs/w0987654/_deploy/"
        }
      ]
    }
  ]
}
```

---

### Beispiel 4: Optionale VS-Code-Einstellung (`settings.json`)

Falls `projects.json` an einem abweichenden Ort liegen soll (z. B. in einem verschlüsselten lokalen Ordner), kann der Pfad in den Benutzer-Einstellungen von VS Code (`Cmd+,` → `settings.json`) gesetzt werden:

```json
{
  "allInklDeploy.configPath": "/Users/max/.config/vscode-all-inkl-deploy/projects.json"
}
```

---

## Weiterführende Dokumente in diesem Repository

- [konzept-v2.md](./konzept-v2.md) – Vollständige überarbeitete Spezifikation (Architektur, Sicherheitsmodell, Abläufe, JSON-Schema, Testplan).
- [konzept-review.md](./konzept-review.md) – Detailliertes technisches Review der ursprünglichen Konzeptfassung mit Begründung aller Änderungen.
- [konzept.md](./konzept.md) – Ursprünglicher Konzeptentwurf (unverändert zum Vergleich).
