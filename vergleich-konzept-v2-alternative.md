# Vergleich: VS-Code-Erweiterung und GitHub-Actions-Alternative

Stand: 28. Dezember 2026

## 1. Gegenstand und Kurzfazit

Verglichen werden die beiden **Konzepte**, nicht fertig implementierte und getestete Lösungen:

- **V2:** [konzept-v2.md](./konzept-v2.md) beschreibt eine lokale macOS-VS-Code-Erweiterung mit zentraler Konfiguration, Vorschau, Sicherung und In-Place-Deployment.
- **Alternative:** [alternative.md](./alternative.md) schlägt GitHub Actions, `rsync --link-dest`, Release-Verzeichnisse und einen `current`-Symlink vor. Der Datenaustausch soll separat erfolgen.

**Kurzfazit:** Die Alternative ist für commitbasierte Deployments und einen schnellen Code-Rollback architektonisch attraktiv. V2 deckt dagegen deutlich mehr lokale Arbeitsabläufe, Vorschau und Datenübertragungen ab. Die Alternative ist daher **kein funktionsgleicher Ersatz**; wichtige Schutzmaßnahmen und Betriebsabläufe sind dort noch zu konkretisieren. Ein atomarer Symlink-Wechsel ist ein Vorteil, aber weder eine Garantie für fehlerfreie Releases noch ein Datenbank-Backup.

## 2. Direkter Vergleich

| Kriterium | V2: lokale Erweiterung | Alternative: GitHub Actions und Releases | Einordnung |
| --- | --- | --- | --- |
| Auslöser | Expliziter Deploy-, Commit- oder Ship-Befehl. Die Erweiterung pusht nicht. | Push auf den konfigurierten Branch startet das Deployment; Freigaben wären zusätzlich zu konfigurieren. | Push und Produktivsetzung sind bei der Alternative enger gekoppelt. |
| Quelle | Arbeitsstand oder Git-Commit; bei Ship genau der erzeugte Commit. | Gepushter Git-Stand, optional auf dem Runner gebaut. | V2 kann bewusst uncommittete und gegebenenfalls Git-ignorierte Dateien deployen. |
| Projekte und Ziele | Zentrale `projects.json`, mehrere Projekte und explizite Zielauswahl. | Workflow im Repository; Wiederverwendung und Trennung von Staging/Production werden vorgeschlagen, aber nicht ausgearbeitet. | Alternative benötigt eine konkrete Konfiguration je Projekt und Ziel. |
| Build | Optional in lokaler Momentaufnahme bzw. Worktree, einschließlich ausdrücklich konfigurierter Build-Umgebungsdateien. | Optional auf einem Linux-Runner. | Betriebssystem, Tool-Versionen, Abhängigkeiten und Build-Secrets können unterschiedliche Ergebnisse erzeugen. |
| Vorschau | Vollständige Deploy- und Löschvorschau, Production-Bestätigung und zweiter Dry-Run vor dem Transfer. | Keine entsprechende Deploy-Vorschau spezifiziert; Git-Diff bzw. Pull Request als vorgeschlagener Ersatz. | Ein Git-Diff zeigt nicht zuverlässig das gebaute Artefakt oder Abweichungen des Servers. |
| Code-Deployment | `rsync` verändert das bestehende Zielverzeichnis; `--delay-updates` und `--delete-delay` verkürzen das Mischzeitfenster. | Neues Release vorbereiten und `current` umschalten. | V2 ist nicht atomar; der Release-Ansatz kann den Pfadwechsel atomar machen. |
| Geschützte Daten | Deklarierte `dataPaths` und Filter schützen Daten beim Code-Deploy. | Daten werden in `shared/` gehalten und in Releases verlinkt. | Beide Verfahren erfordern vollständige, projektspezifische Datenpfade und Schutz vor HTTP-Zugriff. |
| Code-Backup / Rollback | Verifiziertes Server-Backup vor jedem Deploy; Restore oder erneuter Deploy eines älteren Commits. | Vorhandenes altes Release durch Symlink-Wechsel wieder aktivieren. | Release-Rollback ist typischerweise schneller, sofern das Release noch vorhanden und verwendbar ist. |
| Datenübertragung | Ausgewählter Upload/Download mit Vorschau, Sicherung und SQLite-Sonderbehandlung vorgesehen. | Separates Skript oder VS-Code-Task als Idee, ohne ausgearbeiteten Ablauf. | Diese V2-Funktion muss für die Alternative separat entwickelt oder anderweitig abgedeckt werden. |
| Sperren und Fehlerzustand | Lokale und serverseitige Sperren; Journal und Sperre bei unklarem Zustand vorgesehen. | Keine konkrete zielübergreifende Sperr- und Fehlerstrategie spezifiziert. | Parallele oder abgebrochene Läufe müssen für Releases ebenfalls behandelt werden. |
| Status und Nachvollziehbarkeit | Lokales Journal, Statusleiste und Fehlermeldungen nach Phase. | GitHub-Laufhistorie; konkreter serverseitiger Release-Status und Abgleich nicht beschrieben. | Beide Ansätze benötigen eine klare Zuordnung von Commit, Artefakt und aktivem Ziel. |
| SSH-Zugang | Privater Schlüssel und SSH-Agent auf dem Mac; Host-Key-Prüfung. | Deployment-Schlüssel als GitHub-Secret und Zugriff vom Runner. | Anderes Vertrauensmodell; ein dedizierter Schlüssel ist nicht automatisch auf einen einzelnen Zielpfad eingeschränkt. |
| Projektdateien | Keine Deployment-Dateien im Projekt erforderlich. | Mindestens Workflow im Repository; gegebenenfalls weitere Skripte oder wiederverwendbarer Workflow. | Zentralisierung ist bei der Alternative möglich, muss aber entworfen werden. |
| Plattform | macOS-spezifisch; APFS-/Unicode-Prüfungen und GNU-rsync-Voraussetzung. | Runner-seitiger Deploy von Linux; lokale Daten-Tasks bleiben gegebenenfalls plattformspezifisch. | Linux als Runner beseitigt nicht automatisch alle Dateinamen- oder Build-Unterschiede. |

## 3. Sicherheit und Wiederherstellung

### 3.1 Atomarität ist auf den Pfadwechsel begrenzt

Ein entsprechend vorbereiteter Symlink kann durch ein atomares Umbenennen im selben Dateisystem ausgetauscht werden. Das muss mit den tatsächlich verfügbaren Server-Werkzeugen und dem KAS-Document-Root getestet werden. Ein Kopieren oder Löschen und anschließendes Neuanlegen des aktiven Links wäre nicht gleichwertig.

Der Wechsel bedeutet **nicht**, dass alle laufenden Requests gleichzeitig auf den neuen Code umsteigen: Laufende Requests, mehrere Datei-Zugriffe, PHP-Realpath-/OPcache, Hintergrundprozesse oder separat ausgelieferte Assets können noch alte Pfade beziehungsweise Versionen verwenden. Eine kompatible Release-Strategie und Tests bleiben nötig. Die Angabe „0 ms gemischter Stand auf der Website“ in der Alternative ist deshalb zu pauschal.

Ein Health-Check **nach** dem Umschalten kann einen fehlerhaften Release bereits kurzzeitig öffentlich gemacht haben. Ein Check vor dem Umschalten ist nur aussagekräftig, wenn der neue Release tatsächlich separat erreichbar und repräsentativ prüfbar ist. Verhalten bei fehlgeschlagenem Check und fehlgeschlagenem Rollback muss festgelegt werden.

### 3.2 Release ist kein vollständiges Backup

- Alte Releases sichern Code-Artefakte, aber nicht automatisch den aktuellen Inhalt von `shared/`, Uploads oder Datenbanken. Auch V2s Code-Backups schließen Datenpfade aus; V2 sieht separate Datensicherungen bei Datenübertragungen vor, aber kein allgemeines Datenbank-Backup-System.
- Ein Code-Rollback macht Datenbankmigrationen, Schreibvorgänge und externe Seiteneffekte nicht rückgängig. Insbesondere SQLite benötigt einen konsistenten Backup- und Wiederherstellungsplan; Wartungsmodus beziehungsweise ein geeigneter Online-Snapshot ist bei produktiven Schreibzugriffen zu prüfen.
- Das in der Alternative vorgeschlagene separate Daten-Skript beschreibt weder die vollständige Sicherung der Zielseite noch Vorschau, Konfliktbehandlung, Wiederherstellung und Sperren. SQLite-`integrity_check` allein garantiert keine vollständige oder fachlich aktuelle Sicherung.
- Die V2-Beschreibung weist selbst darauf hin, dass SQLite-Dateien während paralleler Schreibzugriffe inkonsistent kopiert werden können. Eine bestandene Integritätsprüfung allein belegt ebenfalls keine Konsistenz mit anderen Daten oder den letzten Schreibvorgängen.
- `shared/`, alte Releases und Arbeitsverzeichnisse dürfen keine Geheimnisse oder Datenbanken über Kundendomain **oder** Systemdomain offenlegen. Document-Root, Symlinks, Dateirechte und Webserver-Regeln müssen real geprüft werden.

### 3.3 Hardlinks und unveränderliche Releases

`--link-dest` kann unveränderte Dateien im neuen Release mit dem vorherigen Release hart verlinken, sofern Dateisystem und passende Datei- und Metadatenbedingungen dies erlauben. Die Releases teilen dann dieselben Inodes:

- Eine nachträgliche **In-Place-Änderung** an einer hart verlinkten Datei verändert auch die anderen verlinkten Releases. Auch Metadatenänderungen wie Rechteänderungen wirken auf den gemeinsamen Inode. Deploy-Code und Anwendung müssen Release-Dateien daher als unveränderlich behandeln; beschreibbare Pfade gehören nach `shared/`.
- Wechselndes Build-Ergebnis, Zeitstempel, Berechtigungen oder Dateisystemgrenzen können die Wiederverwendung vermindern oder verhindern. `--checksum` verursacht zusätzliche Lese- und Rechenarbeit; es ersetzt keinen praktischen Test.
- Retention muss eindeutig definieren, ob das aktive Release mitgezählt wird. Aufräumen darf weder das aktive Release noch ein benötigtes Rollback-Ziel löschen; ein abgebrochener oder paralleler Lauf darf keine anderen Releases beschädigen.
- Hardlinks sparen Platz für identische Dateien, ersetzen aber kein unabhängiges Backup gegen versehentliche Änderungen, Löschung oder Dateisystemschäden.

## 4. Einordnung der Aussagen in der Alternative

| Aussage | Bewertung |
| --- | --- |
| „Nur tatsächlich geänderte Dateien“ bzw. stets nur Änderungen über das Netz | Als Ziel plausibel, aber abhängig von `rsync`-Vergleich, Metadaten, Build-Artefakt und Server-Fähigkeiten. Eine feste Übertragungsmenge ist nicht garantiert. |
| Konkrete Zeiten für Runner-Start, Upload, Deploy und Rollback | Unbelegte Schätzungen, keine Messwerte dieses Projekts. Queue, Netz, Dateianzahl, Prüfsummen, Build, Serverlast und menschliche Freigabe beeinflussen das Ergebnis; bei V2 ist die Bestätigungszeit nicht konstant. |
| „0 Sekunden eigene Wartezeit“ | Der Lauf kann asynchron starten; Überwachung und Behandlung von Fehlern bleiben trotzdem erforderlich. |
| Beispiel 100 MB Code, 5 Stände, 2 MB Änderungen | Nur ein vereinfachtes Rechenbeispiel. V2 rechnet dort mit Live-Stand **plus fünf Backups**, die Alternative mit Basis **plus fünf Änderungen**; die Anzahl aufbewahrter Releases muss für einen fairen Vergleich definiert werden. Metadaten, veränderte Dateien, temporärer Platz und Dateisystemverhalten sind nicht berücksichtigt. |
| „20–45 Minuten Setup“ bzw. „35–50 Zeilen Workflow“ | Schätzung ohne Implementierung und Abnahme. Migration bestehender Daten, Sicherheitsmaßnahmen, Fehlerfälle, Sperren, Wiederherstellung und Tests können deutlich mehr Aufwand verursachen. |
| „macOS-Fallen entfallen komplett“ | Der Transfer des Runner-Artefakts läuft nicht direkt von APFS. Dateinamen können aber bereits lokal oder im Git-Repository problematisch sein; lokale Datenübertragung und unterschiedliche Builds bleiben gesondert zu prüfen. |
| Git-Diff ersetzt die Löschvorschau | Nur teilweise: Git zeigt Änderungen zwischen Git-Ständen, nicht zwingend das fertige Build-Ergebnis, manuelle Serverabweichungen, ausgeschlossene Dateien oder den tatsächlich aktiven Release. |
| GitHub Environment Protection als Gegenmaßnahme | Kann Freigaben und Secret-Zugriff absichern, muss aber passend eingerichtet werden und ersetzt weder Host-Key-Prüfung noch eine Begrenzung der Serverrechte. |
| „Nur zwei Dinge prüfen“ | Nicht ausreichend: Neben Hardlinks und atomarem Wechsel sind unter anderem Webschutz, Shared-Daten, Sperren, Recovery, Builds, Rechte und tatsächlich verfügbare Server-Befehle zu prüfen. |

Der Verweis der Alternative auf `konzept-v2-bewertung.md` beziehungsweise Befunde B01–B08 ist anhand der beiden verglichenen Dokumente nicht nachvollziehbar; eine solche Bewertung wird hier nicht vorausgesetzt.

## 5. Aufwand und Abhängigkeiten

**V2** verlangt eine eigene Erweiterung mit GUI, Validierung, Prozesssteuerung, Sperren, Backup, Restore, Datenübertragung und Tests. Das bedeutet erheblichen Entwicklungs- und Wartungsaufwand; dafür sind Funktionsumfang und viele Fehlerszenarien bereits detailliert beschrieben. Die angegebenen Prüfungen und Tests sind Anforderungen, kein Nachweis einer funktionierenden Implementierung.

**Die Alternative** verwendet verbreitete Bausteine und kann für einen einfachen Code-Deploy weniger eigenen Anwendungscode benötigen. Dafür entstehen Abhängigkeiten von GitHub Actions, Repository-/Environment-Konfiguration und einem SSH-Key im CI-System. Ein produktionsreifer Workflow einschließlich Migration, Betrieb und Wiederherstellung ist in der Alternative noch nicht spezifiziert. Branch-Schutz, Freigaben und Protokollierung existieren nicht automatisch allein durch die Wahl von GitHub.

Beide Ansätze hängen von SSH, Server-Werkzeugen, Speicherplatz und einer korrekten ALL-INKL-Konfiguration ab. Weder ein neuer Deploy noch ein alter Release hilft bei jedem Serverausfall; unabhängige Datensicherungen bleiben notwendig.

## 6. Entscheidungshilfe

| Wichtigste Anforderung | Passendere Richtung | Voraussetzung / Einschränkung |
| --- | --- | --- |
| Uncommitteten Arbeitsstand gezielt deployen; Commit und Deploy unabhängig halten | **V2** | Arbeitsstand bewusst auswählen und Vorschau prüfen. |
| Commitbasierter, im Hintergrund laufender Standard-Deploy mit schnellem Code-Rollback | **Alternative** | Release-Struktur, sichere Umschaltung, Überwachung und Rollback erst implementieren und testen. |
| Vollständige Änderungsvorschau und explizite Freigabe vor jeder Production-Änderung | **V2** | Für die Alternative wären Artefakt-/Zielvergleich und Freigabe zusätzlich auszuarbeiten. |
| Integrierter, gezielter Austausch von Uploads und SQLite | **V2** | Vorgesehene SQLite- und Wiederherstellungsabläufe praktisch absichern; kein Ersatz für allgemeine Backups. |
| Kein privater Deployment-Schlüssel bei GitHub | **V2** oder lokal ausgeführter Release-Ansatz | Ein lokaler Release-Ansatz ist eine weitere Variante, aber in keinem der beiden Dokumente vollständig ausgearbeitet. |
| Bestehenden Webroot ohne Release-Migration beibehalten | **V2** | Dafür bleibt das In-Place-Mischzeitfenster bestehen. |

**Empfehlung:** Wenn ausschließlich versionierter Code nach einem Push produktiv gehen soll, zuerst die Release-Alternative an einem isolierten Testziel erproben und die folgenden Lücken schließen. Wenn Deploy ohne Commit, verpflichtende echte Zielvorschau oder integrierter Datenaustausch zentrale Anforderungen sind, V2 bevorzugen oder diese Funktionen ausdrücklich als Ergänzung zur Alternative einplanen. Eine Kombination aus lokalem Werkzeug und Release-Verzeichnissen ist denkbar, aber ein eigenständiges, noch zu entwerfendes Konzept.

## 7. Voraussetzungen und Abnahmetests für die Alternative

Vor einem produktiven Umstieg mindestens:

1. **Server-Fähigkeiten:** SSH und Host-Key-Prüfung vom Runner, verfügbare `rsync`-/`ln`-/`mv`-Optionen, Hardlinks im selben Dateisystem und atomaren Wechsel an einem Testziel prüfen. KAS-Document-Root und PHP-/Cache-Verhalten verifizieren.
2. **Migration:** Bestehenden Webroot inventarisieren; sämtliche veränderlichen Pfade identifizieren und nach `shared/` migrieren. Lesbarkeit, Schreibrechte und HTTP-Schutz von `shared/`, alten Releases und sensiblen Dateien über beide Domains prüfen.
3. **Artefakt und Vorschau:** Build-Versionen, Secrets, Ausschlüsse und die tatsächlich veröffentlichten Dateien festlegen. Vergleich des fertigen Artefakts mit dem aktiven Release sowie erforderliche Production-Freigabe definieren.
4. **Parallelität:** Deployments pro Ziel serialisieren. GitHub-seitige Concurrency allein koordiniert keine manuellen SSH-Läufe oder andere Repositories; für alle Schreiber eine gemeinsame Serversperre und Recovery nach Abbruch festlegen.
5. **Fehlerfälle:** Abbruch während Upload, Link-Vorbereitung, Umschaltung, Health-Check und Cleanup testen. Für jeden Zeitpunkt dokumentieren, welches Release aktiv ist, wie ein unklarer Zustand erkannt wird und wie die Wiederherstellung erfolgt.
6. **Rollback und Daten:** Code-Rollback praktisch durchführen; Kompatibilität mit Datenbankmigrationen testen. Separate, konsistente Daten-Backups und deren Wiederherstellung einschließlich SQLite und Uploads erproben.
7. **Hardlink-Sicherheit und Retention:** Unveränderlichkeit der Release-Dateien und App-Schreibpfade testen. Aufräumen nur nach erfolgreichem Lauf und mit Schutz des aktiven sowie benötigter vorheriger Releases prüfen; Platz und Inodes messen.
8. **Messung:** Beide Verfahren mit demselben Projekt, Build, Dateisatz und vergleichbaren Sicherheitsprüfungen für Erst-Deploy, kleine und große Änderung sowie Rollback messen. Aktive Bedienzeit und gesamte Laufzeit getrennt ausweisen.
