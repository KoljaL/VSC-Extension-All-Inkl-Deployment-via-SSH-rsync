# Technisches Review zu `konzept.md`

Prüfgegenstand: [konzept.md](./konzept.md) (Stand: 28. Dezember 2026)  
Überarbeitete Neufassung: [konzept-v2.md](./konzept-v2.md)  
Prüfdatum: 28. Dezember 2026

---

## 1. Gesamtbewertung

Das vorliegende Konzept in [konzept.md](./konzept.md) hat eine **ungewöhnlich starke Sicherheits- und Architektur-Grundlage** für ein Einzelentwickler-Werkzeug. Insbesondere die strikte Trennung von Code-Deployments und Datenübertragungen, der Verzicht auf lokale Shell-Aufrufe (`execFile`), die Auslagerung aller Zugangsdaten in `~/.ssh/config`, unveränderliche Momentaufnahmen vor dem Transfer sowie die Ableitung des Systemzustands aus einem atomar geschriebenen Journal sind sehr gut durchdacht.

Gleichzeitig zeigt eine detaillierte Prüfung gegen das tatsächliche Verhalten von **GNU `rsync` 3.x**, **macOS (APFS, NFD-Unicode, fehlendes `/proc`, GUI-`PATH`, modale VS-Code-Dialoge)**, **SQLite im WAL-Modus** und **ALL-INKL Shared Hosting (`kasserver.com`-Webroot, SSH-Handshakes, POSIX-Sperren)** mehrere **kritische Widersprüche, Sicherheitslücken und Fehlalarme**, die in der Praxis zu blockierten Deployments, ungeschützten Backups im Web, SQLite-Beschädigungen oder Namenskollisionen führen würden.

Da die notwendigen Korrekturen fast alle Kapitel betreffen (Konfiguration, JSON-Schema, Filterregeln, `rsync`-Aufrufe, Remote-Befehlsvorlagen, Sperrprotokoll, Backup-Metadaten, SQLite-Ablauf, UI-Bestätigungsfluss und Testplan), wurde das Konzept vollständig überarbeitet in [konzept-v2.md](./konzept-v2.md) neu gefasst.

---

## 2. Stärken des bestehenden Konzepts

1. **Konsequentes Zero-Secret-Design:** Keine Passwörter, Hostnamen, Ports oder Schlüsselpfade in `projects.json`; ausschließliche Nutzung von `~/.ssh/config` und `ssh-agent` mit `BatchMode=yes`.
2. **Klare Trennung von Code und Serverdaten:** `dataPaths` als Pflichtfeld zwingt bei jedem neuen Projekt zu einer expliziten Entscheidung über persistente Daten (`uploads/`, `.env`, SQLite).
3. **Reine Ausschlusslisten statt `.gitignore`-Magie:** Der Verzicht auf Einschlussregeln verhindert Reihenfolgefehler in `rsync`-Filtern zuverlässig.
4. **Momentaufnahmen & TOCTOU-Prüfung:** Sowohl beim lokalen Git-Index (`git write-tree`) als auch vor dem eigentlichen Transfer (zweiter Dry-Run in Schritt 7) werden Race Conditions abgefangen.
5. **Sauberer Stufenplan:** Die Aufteilung in Stufe 0 (Server-Vorprüfungen) bis Stufe 5 begrenzt das Umsetzungsrisiko sinnvoll.

---

## 3. Kritische Befunde (Priorität Hoch / Blocker)

### R01 – Öffentlich abrufbare Backups im `kasserver.com`-Webroot & Widerspruch in Kap. 9.2 / 10

- **Stelle:** Kap. 5.2, 9.2, 10, 15.1
- **Problem:**
  1. Im Beispiel (Kap. 5.2) lautet `remoteWorkDir` `/www/htdocs/w0123456/_deploy/`. Auf ALL-INKL-Servern zeigt die Systemdomain `http(s)://w0123456.kasserver.com/` standardmäßig direkt auf `/www/htdocs/w0123456/`. Damit liegt `_deploy/` inklusive `data-backups/` (mit `.env` und Produktions-SQLite!) im öffentlich erreichbaren Webbaum.
  2. Kap. 10 fordert eine `<remoteWorkDir>/.htaccess` mit `Require all denied`. Kap. 9.2 definiert jedoch eine **abschließende Liste erlaubter Remote-Befehle**, in der **kein einziger Befehl zum Anlegen oder Prüfen von `.htaccess` oder zum Setzen von `0700`-Verzeichnisrechten** existiert.
  3. Wird zuerst `mkdir -p` ausgeführt und fehlt `.htaccess` (oder wird sie versehentlich gelöscht), liegen Backups ungeschützt im Netz.
- **Lösung in V2:**
  - Doppelter Schutz (Defense in Depth): `remoteWorkDir` sowie `backups/`, `data-backups/` und `locks/` erhalten zwingend Dateirechte `0700` (`mkdir -m 700` / `chmod 700`). Da der statische Apache-Prozess auf ALL-INKL unter einer anderen Kennung (`www-data`) als der SSH-/PHP-Benutzer (`w0123456`) läuft, blockiert bereits der Linux-Kernel den Webzugriff unabhängig von `.htaccess`.
  - Zusätzlich wird vor jeder Nutzung per `rsync` eine schreibgeschützte `.htaccess` (`Require all denied`) in `remoteWorkDir` übertragen und in `checkConnection` aktiv per HTTP-Test (sofern URL bekannt) bzw. Dateiprüfung kontrolliert.

---

### R02 – Fehlerhafte `rsync`-Optionen führen in Schritt 7 und 9 systematisch zu „Zustand unklar“

- **Stelle:** Kap. 8.2 (Transferbefehl, Schritte 4, 7, 9), Kap. 9.1
- **Problem:**
  Der Transferbefehl lautet bisher:
  ```text
  <rsync> -rltz -s --checksum --itemize-changes
    --delete-delay --delay-updates
    --chmod=Du=rwx,Dgo=rx,Fu=rw,Fgo=r ...
  ```
  Hier treffen drei technische Probleme aufeinander:
  1. **Fehlendes `-p` (`--perms`) trotz `--chmod`:** Ohne `-p` wendet GNU `rsync` `--chmod` nur eingeschränkt auf neu angelegte Dateien (maskiert durch die Server-`umask`) an, korrigiert aber **keine** bestehenden Dateirechte auf dem Server und prüft sie im Dry-Run nicht konsistent. Umgekehrt erzeugt `fs.mkdtemp` (Kap. 9.1) das Quellverzeichnis mit `0700` – mit `-p` greift `Du=rwx,Dgo=rx` (`0755`), würde aber ohne Schutz auch die Rechte des Ziel-Wurzelverzeichnisses `<remotePath>` (`./`) überschreiben (problematisch bei speziellen Gruppenrechten auf Shared Hosting).
  2. **Fehlendes `-O` (`--omit-dir-times`) trotz `-t`:** `--checksum` gilt in `rsync` nur für reguläre Dateien. Verzeichnisse haben keine Prüfsumme; wegen `-t` meldet `--itemize-changes` bei jedem Worktree/Snapshot für Verzeichnisse `.d..t......`.
  3. **Fehlalarm in Schritt 7 und Schritt 9:** Schreibt die laufende Webanwendung während oder unmittelbar nach Schritt 8 in ein ausgeschlossenes Unterverzeichnis oder eine temporäre Datei, ändert sich die `mtime` des übergeordneten Verzeichnisses (z. B. `./`). Schritt 9 („Prüfung per Dry-Run mit Prüfsummen: keine Unterschiede“) sieht `.d..t...... ./`, wertet das als Fehler, markiert ein **vollständig erfolgreiches Deployment als „Zustand unklar“** und sperrt das Ziel!
- **Lösung in V2:**
  - Verwendung von `-rltpzO` (`--perms` + `--omit-dir-times`) in Kombination mit `--no-implied-dirs` und konfigurierbarem `chmod` (Standard: `Du=rwx,Dgo=rx,Fu=rw,Fgo=r`), wobei die Rechte des Ziel-Stammverzeichnisses `./` vorab geprüft bzw. über Filter/Optionen geschont werden.
  - Exakte Spezifikation des `--itemize-changes`-Parsers: Reine Verzeichnis-Zeitstempeländerungen werden durch `-O` unterbunden; Vergleiche in Schritt 7 und Schritt 9 werten gezielt Datei-, Symlink-, Rechte- und Löscheinträge aus.

---

### R03 – macOS UTF-8-Normalisierung (NFD vs. NFC) & Groß-/Kleinschreibung brechen T38

- **Stelle:** Kap. 8.2, Kap. 14.5 (T38)
- **Problem:**
  - macOS verwendet im Dateisystem und in vielen Werkzeugen zerlegtes Unicode (**UTF-8-MAC / NFD**, z. B. `a` + Combining Diaeresis `U+0308` statt `ä` `U+00E4`), während Linux/ALL-INKL und Webbrowser zusammengesetztes **UTF-8 (NFC)** erwarten.
  - Ohne `--iconv=utf-8-mac,utf-8` überträgt `rsync` NFD-Bytes 1:1 auf den Linux-Server: URLs mit Umlauten liefern `404 Not Found`, Dateinamen erscheinen doppelt (einmal NFD, einmal NFC) und Exclude-Muster in NFC verfehlen NFD-Dateien.
  - Zusätzlich ist macOS APFS standardmäßig **case-insensitive**, Linux (`ext4`/`xfs`) jedoch **case-sensitive**: Existieren auf dem Server in `uploads/` sowohl `bild.jpg` als auch `Bild.jpg`, überschreibt ein Daten-Download auf den Mac eine der beiden Dateien stillschweigend! Und eine lokale Umbenennung `Logo.svg` → `logo.svg` erfordert bei Git/Snapshots besondere Beachtung.
- **Lösung in V2:**
  - Standardmäßige Nutzung von `--iconv=utf-8-mac,utf-8` bei allen Mac↔Server-`rsync`-Aufrufen (lokales Homebrew-`rsync` konvertiert `utf-8-mac`, Server-`rsync` nutzt `utf-8`; Kompatibilität wird in Stufe 0 / `checkConnection` verifiziert).
  - Vorab-Prüfung auf Case-Kollisionen (`toLowerCase()`-Duplikate im selben Ordner) vor jedem Daten-Download auf macOS sowie NFC-Normalisierung aller Filterpfade.

---

### R04 – ID-Kollision bei `<projekt>-<ziel>` in Sperren und Backups

- **Stelle:** Kap. 5.3 (`definitions.id`), Kap. 10 (`locks/<projekt>-<ziel>.lock/`, `backups/<projekt>-<ziel>/`)
- **Problem:**
  Das Schema erlaubt Bindestriche sowohl in Projekt-IDs als auch in Ziel-IDs (`^[a-z0-9][a-z0-9_-]*$`). Teilen sich Projekte dasselbe `remoteWorkDir` (wie in Beispiel 5.2 ausdrücklich vorgesehen!), kollidieren:
  - Projekt `shop-eu` + Ziel `test` → `shop-eu-test`
  - Projekt `shop` + Ziel `eu-test` → `shop-eu-test`
  Beide Projekte teilen sich dann dieselbe Sperre und **löschen gegenseitig ihre Backups** bei der `backupRetention`-Bereinigung! Dasselbe gilt für lokale Sperrdateien und Backup-Ordner.
- **Lösung in V2:**
  - Hierarchische Verzeichnisstruktur statt Bindestrich-Verkettung:
    - Server: `locks/<projekt>/<ziel>.lock/`, `backups/<projekt>/<ziel>/<zeit>-<lauf>/`, `data-backups/<projekt>/<ziel>/<zeit>-<lauf>/`
    - Lokal: `locks/<projekt>/<ziel>.lock`, `backups/<projekt>/<ziel>/<zeit>-<lauf>/`, `journal/<projekt>/<ziel>/<zeit>-<lauf>.json`
  - Damit sind Kollisionen konstruktiv ausgeschlossen.

---

### R05 – Widersprüche bei „Server wiederherstellen“ (fehlende Speicherung des damaligen Filters & Löschverhalten)

- **Stelle:** Kap. 8.6, Kap. 10, Kap. 11
- **Problem:**
  1. Kap. 8.6 schreibt: *„Der Filter ist die Summe aus dem Filter des damaligen Laufs und dem heutigen.“* Weder das Journal-JSON (Kap. 11) noch das Backup-Verzeichnis auf dem Server (Kap. 10) speichert jedoch den Filter des damaligen Laufs! Und bei Nutzung von zwei Rechnern (Kap. 9.4 / T32) liegt ein rein lokales Journal auf Rechner B gar nicht vor.
  2. Kap. 8.6 gibt nicht an, ob `rsync` bei der Wiederherstellung `--delete-delay` nutzt. Ohne `--delete-delay` bleiben fehlerhaft neu hochgeladene Dateien (z. B. aus einem abgebrochenen Deploy) auf dem Server liegen; der Server kehrt also **nicht** in den Vorzustand zurück. Mit `--delete-delay` (ohne `--delete-excluded`) und dem Vereinigungsfilter aus altem + aktuellem Filter werden neu hinzugekommene Code-Dateien sauber entfernt, während sowohl damals als auch heute geschützte Pfade unangetastet bleiben.
- **Lösung in V2:**
  - Jedes Backup auf dem Server erhält eine Begleitdatei `<backupPfad>.meta.json` (inkl. `runId`, `createdAt`, `commit`, `effectiveExcludes`), und auch das lokale Journal speichert `effectiveExcludes`.
  - Wiederherstellung läuft explizit mit `--delete-delay` (niemals `--delete-excluded`) und der Vereinigungsmenge aus `meta.effectiveExcludes` und aktuellem Projektfilter.

---

### R06 – Widersprüche und Korruptionsrisiken bei „Daten übertragen“ & SQLite

- **Stelle:** Kap. 5.3, 8.7, 8.8, 9.2
- **Problem:**
  1. **Fehlende Remote-Befehle in Kap. 9.2:** Kap. 8.7 verlangt eine Vorschau mit **Größe und Änderungsdatum** sowie Prüfung auf fehlende Quellen – auch für Einzeldateien wie `.env` und `data/app.sqlite`. Kap. 9.2 erlaubt aber nur `test -d <pfad>` (schlägt bei Dateien fehl!) und `du -sk <pfad>` (liefert kein Änderungsdatum!).
  2. **Fehlender `sqlite3Path` in `tools`:** Kap. 8.7 setzt lokal `sqlite3` voraus, aber weder `tools` in `projects.json` noch das JSON-Schema noch `checkConnection` kennen `sqlite3Path`.
  3. **SQLite-Korruptionsgefahr bei Upload & Download:**
     - Beim **Upload (Mac → Server)** überträgt Kap. 8.7 `app.sqlite`, `-wal` und `-journal` einzeln per `rsync` und löscht vorher am Ziel `-shm` und fehlende Begleitdateien. Da `rsync` Dateien nacheinander umbenennt, entsteht auf dem Server ein Zeitfenster mit nicht zusammenpassender Hauptdatei und `-wal`. Dabei steht lokal auf macOS `sqlite3` zur Verfügung, womit per `sqlite3 <db> ".backup '<temp>'"` vorab eine **einzige, vollständig konsistente, WAL-freie Datenbankdatei** erzeugt werden kann!
     - Beim **Download (Server → Mac)** überschreibt Kap. 8.7 zuerst die lokale Datenbank und prüft erst *danach* `PRAGMA integrity_check`. Wurde auf dem Server während des Kopierens geschrieben, ist die lokale Arbeitsdatenbank bereits durch eine defekte Kopie ersetzt. Besser: Download zuerst in ein lokales Temp-Verzeichnis, dort `PRAGMA integrity_check` + Konsolidierung per `.backup`, und **erst bei `ok`** Übernahme an den Zielort.
     - Bei der **Server-Datensicherung** (`rsync -a <quelle> <ziel>` in Kap. 9.2) fehlen für SQLite-Einträge die Begleitdateien `-wal` und `-journal`, sofern `<quelle>` nur `data/app.sqlite` ist.
  4. **„Datensicherung zurückspielen“ (Kap. 8.8):** Ohne `--delete-delay` innerhalb des gesicherten Verzeichnispfads werden versehentlich hochgeladene Dateien beim Zurückspielen der Datensicherung nicht wieder entfernt.
- **Lösung in V2:**
  - `tools.sqlite3Path` (Standard `/usr/bin/sqlite3`) ergänzt.
  - Remote-Metadatenabfrage über `rsync --list-only` bzw. `stat -c '%F|%s|%Y' -- <pfad>` in die Vorlagenliste aufgenommen (funktioniert für Dateien und Verzeichnisse und liefert exakte Größe + Änderungszeitpunkt).
  - SQLite-Upload erzeugt lokal per `.backup` eine konsistente Einzeldatei, prüft diese mit `PRAGMA integrity_check`, lädt sie hoch und räumt Begleitdateien sauber auf; SQLite-Download prüft erst im Temp-Ordner vor dem Überschreiben; Server-Datensicherung sichert vorhandene `-wal`/`-journal`-Dateien mit.
  - „Datensicherung zurückspielen“ stellt exakt den gesicherten Stand wieder her (inkl. `--delete-delay` innerhalb des betroffenen Datenpfads).

---

### R07 – Modale VS-Code-Dialoge blockieren den Ausgabekanal bei großen Löschlisten

- **Stelle:** Kap. 5.4 (`maxDeletePreviewInDialog`), Kap. 14.2 (T13)
- **Problem:**
  Kap. 5.4 und T13 gehen davon aus, dass im Bestätigungsdialog nur 15 Löschpfade stehen und der Benutzer bei 500 Löschungen vor dem Klick auf „Bestätigen“ die vollständige Liste im Ausgabekanal („ALL-INKL Deploy“) liest. In VS Code unter macOS öffnet `showWarningMessage(..., { modal: true })` jedoch ein natives modales Systemfenster, das **jegliches Scrollen oder Wechseln in den Ausgabekanal komplett blockiert**, solange der Dialog offen ist! Nicht-modale Benachrichtigungen wiederum schneiden mehrzeilige Details ab.
- **Lösung in V2:**
  - Zweistufiger bzw. editorbasierter Vorschau-Fluss: Vor der Bestätigung öffnet die Erweiterung ein schreibgeschütztes Vorschau-Dokument im Editor (`vscode.workspace.openTextDocument`, Schema `allinkl-preview:`), in dem **alle** neuen, geänderten, ignorierten und zu löschenden Dateien übersichtlich durchsuchbar stehen. Die anschließende Bestätigung erfolgt über `QuickPick` / `InputBox` (nicht-blockierend für Editor-Scrollen bzw. erst nach Sichtung), bei Überschreiten von `maxDeletesBeforeWarning` auf Production zusätzlich mit Eingabe der Projekt-ID oder Löschzahl.

---

## 4. Mittlere Architektur- und Logiklücken

### R08 – Widerspruch bei „Arbeitsordner laut Git sauber“ und Git-ignorierten Dateien (Kap. 8.1 / 8.2)

- **Problem:**
  Kap. 8.2 sagt einerseits: *„Ist der Arbeitsordner laut Git sauber, entfällt die Frage nach der Quelle.“* Direkt danach heißt es: *„Von Git ignorierte Dateien gehören auch bei sauberem Ordner zum Arbeitsstand und werden in der Vorschau gekennzeichnet.“*
  Ist `git status` sauber, existieren aber lokal Git-ignorierte Dateien, die **nicht** in `excludes` stehen (z. B. lokal installiertes `vendor/`, kompilierte Assets oder lokale Testdateien), bleibt unklar, ob ohne Rückfrage `HEAD` (Worktree ohne Ignoriertes) oder der Arbeitsstand (inkl. Ignoriertem, dann aber im Journal als „nicht committet“!) übertragen wird.
  Außerdem kopiert Kap. 8.1 bei Nicht-Build-Projekten für den Arbeitsstand zunächst den gesamten Ordner *inklusive* `node_modules/` in `/tmp`, obwohl `node_modules/` beim Transfer ohnehin ausgeschlossen wird.
- **Lösung in V2:**
  - Klare Entscheidungsregel: Die Quellenauswahl entfällt **nur dann**, wenn weder geänderte/unversionierte Dateien **noch** nicht-ausgeschlossene Git-ignorierte Dateien im Arbeitsordner existieren (Arbeitsstand == `HEAD` nach Anwendung der Deploy-Filter). Andernfalls wählt der Benutzer explizit zwischen `Arbeitsstand` und `Letzter Commit (HEAD)`.
  - Beim Kopieren des Arbeitsstand-Snapshots werden bei Nicht-Build-Projekten alle Deploy-Excludes sofort ausgelassen; bei Build-Projekten werden `.git`, `dataPaths` und `node_modules/` ausgelassen (bzw. optional `build.copyNodeModules: false`).

---

### R09 – Bezugspunkt von Filtern bei Build-Projekten (`outputDir != "."`) & Build-Umgebungsvariablen

- **Stelle:** Kap. 6.1, Kap. 8.1, Kap. 15.3
- **Problem:**
  1. Bei Projekten mit `build.outputDir: "dist"` ist das `rsync`-Quellverzeichnis `<snapshot>/dist/`, nicht `<snapshot>/`. Kap. 6.1 verankert sowohl `dataPaths[].remote` als auch `dataPaths[].local` mit führendem `/` im `rsync`-Filter. Während `/<remote>` exakt zum Ziel `<remotePath>` passt und Serverdaten schützt, bezieht sich `local` auf `localPath` (nicht auf `dist/`). Ein `local`-Pfad wie `public/uploads/` könnte sogar versehentlich einen gleichnamigen Code-Pfad in `dist/` ausschließen.
  2. Kap. 15.3 benennt als ungelöstes Problem, dass viele Frontend-Builds (Vite, Astro, Next Static Export) lokale `.env.production`-Variablen benötigen, die bei Commit-Deploys (`git worktree`) nicht im Repository liegen.
- **Lösung in V2:**
  - Saubere Trennung: `dataPaths[].local` wird beim Erstellen der lokalen Momentaufnahme aus `localPath` ausgeschlossen (und in Git-Commit-Dialogen gesperrt); im `rsync`-Transferfilter zum Server werden `dataPaths[].remote` (mit führendem `/`) verankert. Falls `outputDir == "."`, wird sicherheitshalber zusätzlich `/<local>` ausgeschlossen, damit auch versehentlich in Git eingecheckte lokale Datenpfade nie bei einem Commit-Deploy hochgeladen werden.
  - Optionales Feld `build.envFiles` (z. B. `[".env.production"]`), das definierte lokale Umgebungsdateien für die Dauer des Builds in den Snapshot kopiert, ohne sie im `outputDir` mitzuübertragen (sofern `outputDir != "."` bzw. über Exclude geschützt).

---

### R10 – Race Condition beim Lösen der Serversperre (`rm -r` ohne Inhaberprüfung)

- **Stelle:** Kap. 9.2, 9.3, 9.4
- **Problem:**
  Bei der **lokalen** Sperre (Kap. 9.3) wird das Token vor dem Löschen geprüft. Bei der **Serversperre** (Kap. 9.2 / 9.4) führt `finally` jedoch blind `rm -r <sperre>` aus!
  Hängt Rechner A bei einer Netzwerkstörung, löst Rechner B nach Prüfung die verwaiste Sperre und startet ein neues Deployment, und wacht der hängende Prozess auf Rechner A kurz darauf im `finally`-Block auf, löscht Rechner A mit `rm -r <sperre>` **die aktive Sperre von Rechner B** mitten im Transfer! Zudem ist `rm -r` unnötig mächtig.
- **Lösung in V2:**
  - Normales Freigeben der Serversperre nutzt ausschließlich `rmdir <sperre>/<eigene-kennung> && rmdir <sperre>`.
  - `rmdir` schlägt sofort und zerstörungsfrei fehl, falls `<eigene-kennung>` nicht mehr existiert oder ein anderer Rechner inzwischen eine eigene Kennung eingetragen hat, und kann niemals nicht-leere Verzeichnisse rekursiv löschen.

---

### R11 – Git-Index-Mutation bei Abbruch, fehlender GUI-`PATH` für Hooks & fehlender Branch-Schutz

- **Stelle:** Kap. 5.4, 8.2, 8.3
- **Problem:**
  1. Wählt der Benutzer in Kap. 8.3 bei leerem Index Dateien aus, führt Schritt 4 sofort `git add -A -- <auswahl>` auf dem echten Repository aus. Bricht der Benutzer in Schritt 6 die Commit-Nachricht mit `Esc` ab, bleibt der Index verändert zurück – beim nächsten Aufruf greift Schritt 3 (*„Gibt es bereits Gestagtes: nur diesen Stand committen oder abbrechen“*), sodass die Dateiauswahl gesperrt ist!
  2. Unter macOS startet VS Code aus dem Dock mit minimalem `PATH` (`/usr/bin:/bin:/usr/sbin:/sbin`). `tools.searchPath` wird laut Kap. 5.4 nur für Build-Befehle genutzt – Git-Hooks (`husky`, `lint-staged`, `composer`, Commit-Signierung) in `git commit` scheitern dann mit `command not found`.
  3. Es gibt keinen Schutz davor, versehentlich von einem Feature-/Experiment-Branch aus nach `production` zu deployen, und das Verhalten bei fehlendem `gitRemote` oder leerem Repository (`HEAD` existiert noch nicht) ist undefiniert.
- **Lösung in V2:**
  - `git add` erfolgt entweder erst **nach** Eingabe der Commit-Nachricht (unmittelbar vor `git commit` nach Hash-Prüfung der ausgewählten Arbeitsdateien) oder wird bei Abbruch im `finally`-Block sauber auf den vorherigen leeren Index zurückgesetzt (`git reset --`).
  - `tools.searchPath` wird für Build- **und** Git-Prozesse in `PATH` ergänzt.
  - Optionales Feld `productionBranch` je Projekt (Standard-Warnung, wenn auf `production` von einem anderen Branch als z. B. `main` deployt wird) sowie klare Prüfung auf mindestens einen vorhandenen Commit bei Commit-basierten Aktionen.

---

### R12 – SSH-Verbindungsflut (11–14 Handshakes pro Deploy) & Domain-Fallstrick in `~/.ssh/config`

- **Stelle:** Kap. 4.1, Kap. 8.2
- **Problem:**
  1. Ein einzelner Deploy-Lauf öffnet 11 bis 14 separate SSH-Verbindungen (Verbindungstest, `mkdir`, Lock, Owner, Dry-Run 1, Server-Backup, Backup-Check, Dry-Run 2, Transfer, Post-Check, Retention-`find`, Retention-`rm`, Unlock). Auf Shared Hosting kostet das 10–20 Sekunden Wartezeit und kann Rate-Limits (`MaxStartups` / Fail2ban) auslösen.
  2. Kap. 4.1 nutzt `HostName alpha-domain.de`. Liegt die Domain hinter Cloudflare, einem Reverse-Proxy oder zeigt während eines Umzugs noch auf den alten Server, schlägt SSH fehl oder verbindet mit dem falschen Server!
- **Lösung in V2:**
  - Empfehlung von `<account>.kasserver.com` (z. B. `w0123456.kasserver.com`) als `HostName` in `~/.ssh/config`.
  - Automatisches SSH-Multiplexing über ein kurzlebiges Socket-Verzeichnis mit kurzem Pfad (`/tmp/allinkl-ssh-<uid>/%C`, wegen des 104-Byte-Limits für Unix-Domain-Sockets unter macOS!) via `-o ControlMaster=auto -o ControlPath=... -o ControlPersist=60s` sowie `ServerAliveCountMax=3`.

---

### R13 – „Server-Abweichungen prüfen“ (Drift-Check) scheitert bei Build-Projekten ohne Build

- **Stelle:** Kap. 8.9
- **Problem:**
  Kap. 8.9 definiert den Drift-Check als Dry-Run gegen den letzten Commit. Bei Projekten mit `build` (z. B. `outputDir: "dist"`) enthält der Git-Commit nur Quelldateien (`src/`), nicht das gebaute `dist/`. Ohne Ausführung des Snapshot-Builds im Worktree ist kein sinnvoller Vergleich mit dem Server möglich.
- **Lösung in V2:**
  - Bei Build-Projekten erzeugt auch `checkDrift` einen temporären Worktree von `HEAD`, führt den Build darin aus und vergleicht `outputDir` per Dry-Run mit dem Server (mit vorherigem Hinweis auf die Build-Dauer).

---

## 5. Kleinere Schema-, Plattform- und UX-Details

| Nr. | Bereich | Befund | Korrektur in `konzept-v2.md` |
| --- | --- | --- | --- |
| **R14** | JSON-Schema (`excludeList`) | `^(?![+-] )(?![!#;])` lässt `+_` und `-_` (in GNU `rsync` Kurzform mit Unterstrich!) sowie führende Leerzeichen vor Kommentaren/Modifikatoren durch. | Verschärft auf `^(?!\\s*[+-][ _])(?!\\s*[!#;])(?!\\s*$)` ohne Zeilenumbrüche. |
| **R15** | JSON-Schema (`outputDir` & `remoteBasePattern`) | `outputDir`-Regex ließ im Gegensatz zu `relPath` doppelte Schrägstriche `//` und `/-` zu; ungültige Regex in `remoteBasePattern` würde zur Laufzeit `SyntaxError` werfen. | `outputDir` erlaubt exakt `.` oder `relPath`; Config Validator fängt ungültige `RegExp`-Syntax in `remoteBasePattern` ab. |
| **R16** | macOS Prozess-Startzeit (Kap. 9.3) | macOS besitzt kein `/proc/<pid>/stat`; `ps -o lstart=` liefert ohne Locale-Fix sprachabhängige Datumsformate. | Explizite Abfrage über `/bin/ps -p <pid> -o lstart=` mit Umgebungsvariable `LC_ALL=C` plus In-Memory-Sperre je Extension-Host. |
| **R17** | Statusleiste & Multi-Root-Workspaces (Kap. 7.2 / 7.3) | Unklar, welches Ziel die Statusleiste bei Projekten mit `staging` + `production` zeigt (ein erfolgreicher Staging-Lauf dürfte niemals ein `ZUSTAND UNKLAR` auf `prod` verdecken!); Verhalten bei Multi-Root-Workspaces fehlt. | Klare Prioritätsreihenfolge in der Statusleiste (`ZUSTAND UNKLAR` vor `production`-Status, Tooltip zeigt alle Ziele) und Projektauswahl bei Multi-Root-Workspaces. |

---

## 6. Übersicht der Änderungen von `konzept.md` zu `konzept-v2.md`

| Kapitel | Wichtigste Neuerungen in [konzept-v2.md](./konzept-v2.md) |
| --- | --- |
| **Kap. 4 (Einrichtung)** | `w0123456.kasserver.com` statt Kundendomain; hierarchische lokale Ablage unter `~/.config/vscode-all-inkl-deploy/`; `sqlite3` ergänzt. |
| **Kap. 5 (Konfiguration & Schema)** | `sqlite3Path`, `chmod`, `productionBranch`, `build.envFiles` ergänzt; Schema-Regexes für `excludeList` und `outputDir` gehärtet. |
| **Kap. 6 (Filter)** | Saubere Trennung zwischen Snapshot-Filter (`localPath`-relativ) und Transfer-/Server-Filter (`remotePath`-relativ); NFC-Normalisierung. |
| **Kap. 7 (Bedienung & UI)** | Editor-basierte Vorschau (`allinkl-preview:`) statt scroll-blockierender Modal-Dialoge; Statusleisten-Priorisierung für Multi-Target; Multi-Root-Unterstützung. |
| **Kap. 8 (Abläufe)** | Korrigierter `rsync`-Befehl (`-rltpzO`, `--iconv=utf-8-mac,utf-8`, SSH-Multiplexing); widerspruchsfreie Quellenwahl bei Git-ignorierten Dateien; transaktionales Staging bei Commit/Ship; konsistenter SQLite-Snapshot per `.backup` & Vorab-Integritätsprüfung im Temp-Ordner; Backup-Metadaten & `--delete-delay` bei Restore. |
| **Kap. 9 (Sicherheit)** | `0700`-Rechte + `.htaccess`-Transfer für `remoteWorkDir`; Inhaber-geprüftes `rmdir` statt blindem `rm -r` bei Serversperren; vollständige Remote-Vorlagenliste inkl. `stat`/`rsync --list-only`; macOS-sichere PID-Prüfung (`LC_ALL=C ps`). |
| **Kap. 10–17 (Backups, Journal, Tests)** | Kollisionsfreie `<projekt>/<ziel>/`-Pfade; `<backup>.meta.json` auf dem Server; `effectiveExcludes` im Journal; erweiterte Testfälle (T39–T44) und Vorprüfungen in Stufe 0 (`--iconv`, `0700`-Webschutz). |
