[English Help](Help)
# Demos
- [genwiki39-demo](https://genwiki39.genealogy.net/djvu-viewer/)
- [RWTH Aachen demo](https://djvu-viewer.wikidata.dbis.rwth-aachen.de/)

# Dokumentation
- [DjVu-Katalog und Viewer](https://wiki.bitplan.com/index.php/djvu-viewer)

# DjVu Viewer
<img width="1157" height="558" alt="grafik" src="https://github.com/user-attachments/assets/e621af73-2f7f-408b-b165-18743445bf35" />

## Navigationssteuerung

| Symbol | Funktion | Beschreibung |
|------|----------|-------------|
| ⬅️ | **Return** | Zurück zum Wiki |
| ⏮️ | **First Page** | Springe zu Seite 1 |
| ⏪ | **Previous 10 Pages** | Schnell zurückblättern |
| ◀️ | **Previous Page** | Eine Seite zurück |
| `1 ▼ / 39` | **Page Selector** | Dropdown für aktuelle Seite (Seite 1 von insgesamt 39) |
| ▶️ | **Next Page** | Eine Seite vor |
| ⏩ | **Next 10 Pages** | Schnell vorblättern |
| ⏭️ | **Last Page** | Springe zu Seite 39 |
| ⬇️ | **Download page** | Das aktuelle Dokument als PNG herunterladen |
| 📦 | **Download package** | Die komplette tar/zip-Datei herunterladen |
| ❓ | **Help** | Dokumentation/Anleitung öffnen |

# DjVu Mediawiki Problem
DjVu-Dateien werden auf MediaWiki 1.39+ Wikis nicht mehr korrekt angezeigt, wenn sich die DjVu-Dateien im indizierten Modus befinden / "unbundled" sind. Das bedeutet, dass sie aus mehreren Dateien bestehen, die für die Anzeige geladen werden müssen. Aufgrund einer Änderung in der Bildverarbeitungs-API der MediaWiki-Software funktioniert dies nicht mehr und die Vorschau wird fehlerhaft mit 0x0 Pixeln angezeigt.

<img width="600" height="121" alt="grafik" src="https://github.com/user-attachments/assets/5c407caf-ba68-42b1-8196-cf5c9a8696ba" />

siehe [Wikimedia phabricator #T301291](https://phabricator.wikimedia.org/T301291#11490928)

# DjVu-Katalog
## Menü
### Anonym
<img width="1065" height="57" alt="grafik" src="https://github.com/user-attachments/assets/ef8ba364-7399-4b68-a746-d939f27b651f" />

### Menüpunkte (Links nach rechts)

| Symbol | Label | Zweck |
|------|-------|---------|
| ☰ | *(Menu)* | Seitenleiste oder mobiles Menü umschalten |
| 🏠 | **HOME** | Zurück zum Haupt-Dashboard |
| ⚙️ | **SETTINGS** | App-Einstellungen und Optionen konfigurieren |
| 👤 | **?** | Benutzerkonto-Menü oder Login-Status |
| 📋 | **DJVU ARCHIVES** | zip/tar DjVu-Archive durchsuchen/herunterladen |
| 🖼️ | **DJVU WIKI IMAGES** | DjVu-Bilddateiliste online vom Wiki abrufen  |
| ⚙️ | **GITHUB** | Link zum Quellcode-Repository |
| 💬 | **CHAT** | Am Chat/Diskussion teilnehmen |
| ❓ | **HELP** | Diese Hilfedokumentation öffnen |
| ℹ️ | **ABOUT** | App-Version und weitere Links |


### Angemeldet
<img width="1271" height="63" alt="grafik" src="https://github.com/user-attachments/assets/b49811d0-ee51-4b14-b466-5c86f4ad099c" />


## Archiv-Browser
<img width="1743" height="366" alt="grafik" src="https://github.com/user-attachments/assets/a4eff02e-7089-4442-a5bd-48eff20672f6" />

Diese Tabelle zeigt **4.288 DjVu-Dateien**, die in zip/tar-Archiven gespeichert sind. Jede Zeile steht für ein Dokument.

### Spaltenreferenz

| Spalte | Was angezeigt wird | Beispiel |
|--------|---------------|---------|
| # | Zeilennummer | 1, 2, 3... |
| Wiki | Link zur ursprünglichen Wiki-Seite | Blauer, anklickbarer Dateiname |
| New | Link zur zum Migrations-Wiki | Gleicher Dateiname |
| Package | Link zum DjVu-Viewer | Gleicher Dateiname |
| Debug | Lupe = Dateimetadaten untersuchen | 🔍 |
| Filesize | Einzeldateigröße (Bytes) | 6256607 = ~6MB |
| Pages | Anzahl der Seiten im Dokument | 1 |
| Date | Wann die Datei erstellt wurde | 2017-04-01 |
| Bundled | ✓ = gebündeltes DjVu, leer = indiziert | ✓ oder leer |
| Package_size | Größe des zip der tar Archives der diese Datei enthält | 70461440 = ~70MB |
| Package_date | Wann das Archiv erstellt wurde | 2025-02-28 |

- **Klicken Sie auf einen blauen Link** → DjVu-Datei ansehen/herunterladen
- **Klicken Sie auf 🔍 (Debug)** → Detaillierte Dateiinformationen anzeigen
- **Spalten sortieren** → Klicken Sie auf die Spaltenüberschriften mit den ▼ Pfeilen

### Filter
<img width="164" height="117" alt="grafik" src="https://github.com/user-attachments/assets/c5216f12-0c2d-446d-b56b-4352647d4735" />

Eingabe von [AG-Grid Filter Optionen](https://www.ag-grid.com/javascript-data-grid/filtering/)

## WikiImages-Browser
<img width="1345" height="289" alt="grafik" src="https://github.com/user-attachments/assets/0aa36807-1493-440b-8eb5-16d4dad4b263" />

Diese Ansicht **fragt die konfigurierten MediaWiki-Wikis in Echtzeit ab**, um DjVu-Dateimetadaten direkt von deren API abzurufen. Dies unterscheidet sich von der Archivansicht.

### Obere Steuerelemente

| Steuerelement | Zweck | Beispiel |
|---------|---------|---------|
| **Wiki dropdown** | Wählen Sie aus, welches MediaWiki abgefragt werden soll | `https://wiki.genealogy.net` |
| **Limit dropdown** | Maximale Anzahl der abzurufenden Ergebnisse | `100` |
| **🔄 Refresh button** | Daten erneut von der API abrufen | Zum Neuladen klicken |

### Statusleiste
```
Fetching from MediaWiki 200/100
```
- **200** = Insgesamt vom Wiki abgerufene DjVu-Dateien
- **/100** = Begrenzt auf 100 Ergebnisse (basierend auf der "Limit"-Einstellung)

### Tabellenspalten

| Spalte | Was angezeigt wird | Beispiel |
|--------|---------------|---------|
| # | Zeilennummer | 1, 2, 3 |
| Wiki | Link zur ursprünglichen Wiki-Seite | Blauer Dateinamen-Link |
| New | Link zum Öffnen in neuem Fenster | Gleicher Dateiname |
| Package | Link zum Speicherort des zip/tar Archiv | Gleicher Dateiname |
| Debug | 🔍 Dateimetadaten untersuchen | Lupen-Symbol |
| Size | Dateigröße in Bytes | 5489, 838675 |
| Pages | Anzahl der Seiten | 1 |
| Timestamp | Wann die Datei **ins Wiki hochgeladen** wurde | 2007-12-21T16:50:55Z |
| User | Wiki-Benutzername des Uploaders | VoDe1963, MLCarl3 |

## DjvuDebug-Ansicht
<img width="907" height="564" alt="grafik" src="https://github.com/user-attachments/assets/699d768c-243e-4bf1-b38c-781ceb8bd978" />
Die `DjVuDebug`-Oberfläche bietet ein Kontrollpanel zur Diagnose und Behebung von Problemen mit DjVu-Dateien auf MediaWiki-Installationen, insbesondere zur Behebung von "0x0 Pixel"- oder fehlenden Thumbnail-Fehlern, die durch nicht gebündelte (indirekte/indizierte) Dateien verursacht werden.

### Bundle-Button (Archiv-Icon)
Der **Bundle**-Button
<img width="49" height="33" alt="grafik" src="https://github.com/user-attachments/assets/13aa2214-0d65-4c5d-9537-b31830f85eaf" />
ist das primäre Reparaturwerkzeug.

*   **Funktion:** Konvertiert automatisch eine "Indirect/Indexed" DjVu-Datei in ein "Bundled"-Format.
*   **Wozu nutzen?** Neuere MediaWiki-Versionen unterstützen ungebündelte DjVu-Dateien nicht mehr zuverlässig. Wenn eine Datei 0 Seiten oder 0x0 Abmessungen anzeigt, muss sie gebündelt werden.
*   **Prozess:**
    1.  **Backup:** Erstellt zunächst ein ZIP-Backup der ursprünglichen Dateistruktur (gespeichert im Backup-Verzeichnis des Servers).
    2.  **Konvertieren:** Führt `djvmcvt -b` aus, um alle indirekten Seitendateien in eine einzelne gebündelte `.djvu`-Datei zusammenzuführen.
    3.  **Entfernen:** Entfernt überflüssige Unterdateien, bei denen es sich um Dutzende, Hunderte oder Tausende nicht mehr benötigter Dateien handeln kann.
    3.  **Ersetzen:** Ersetzt die Originaldatei durch die neue gebündelte Version.
    4.  **Aktualisieren:** Führt einen Docker-Befehl aus (falls konfiguriert), um die MediaWiki-Bildmetadaten zu aktualisieren, wodurch die Anzeige im Wiki sofort korrigiert wird.

<details>
<summary><strong>Bundling-Skript Übersicht</strong></summary>

Im Hintergrund führt das Tool diese Schritte aus, die alternativ auch als eigenständiges Bash-Skript generiert werden können:

```bash
#!/bin/bash
# 1. Backup-ZIP erstellen
zip -j backup.zip original.djvu page_files*.djvu

# 2. In gebündeltes Format konvertieren
djvmcvt -b "original.djvu" "bundled_temp.djvu"

# 3. Ersetzen und bereinigen
mv "bundled_temp.djvu" "original.djvu"

# 4. MediaWiki-Metadaten-Aktualisierung auslösen
php maintenance/refreshImageMetadata.php --force --mime=image/vnd.djvu ...
```
</details>

### Dateistatus-Indikatoren
Die Oberfläche zeigt den aktuellen Status der Datei an, um Ihnen bei der Entscheidung zu helfen, ob eine Bündelung erforderlich ist.

| Indikator | Beschreibung |
| :--- | :--- |
| **Format** | Zeigt **Independent/Bundled** (Gut) oder **Indirect/Indexed** (Muss gebündelt werden). |
| **Pages (Doc vs Dir)** | Nichtübereinstimmungen deuten hier auf Dateikorruption oder abgetrennte Seitendateien hin. |
| **Bundled Checkbox** | Befindet sich in der Karte "Bundling State". Angehakt ✅, wenn die Datei bereits gültig ist. |

### Debug-Raster
Eine detaillierte Tabelle, die jede Seite im DjVu-Dokument auflistet.
*   **Status** (✅/❌): Zeigt an, ob bestimmte Seiten beschädigt sind.
*   **View/PNG:** Direkte Links, um bestimmte Seiten anzusehen oder als PNGs zu Testzwecken herunterzuladen.


## So reparieren Sie eine defekte DjVu-Datei

1.  Navigieren Sie zur Seite **DjVu Debug** für die problematische Datei.
2.  Überprüfen Sie das Feld **Format**. Wenn dort "Indirect/Indexed" steht, muss die Datei repariert werden.
3.  Klicken Sie auf den **Bundle**-Button ( 📦 ) in der oberen Symbolleiste.
4.  Warten Sie auf die Fortschrittsmeldung. Das Tool wird:
    *   Ein Backup erstellen.
    *   Die Datei konvertieren.
    *   Die Metadaten neu laden.
5.  Aktualisieren Sie die Seite mit dem **Refresh**-Button ( 🔄 ). Das Format sollte nun "Bundled" lauten.

## Konfiguration

Der DjVu Viewer erfordert das Setzen mehrerer Konfigurationspfade. Unten sehen Sie eine Beispielkonfiguration mit Erklärungen:

### Beispielkonfiguration

```yaml
# wf 2026-01-02
# Pfad zum Verzeichnis, das DjVu-Archive im zip/tar Format enthält
package_path: /var/www/mediawiki/sites/genwiki.genealogy.net/djvu/djvu_images

# Pfad zum MediaWiki-Bilderverzeichnis
images_path: /var/www/mediawiki/sites/genwiki.genealogy.net/images

# Basis-URL der MediaWiki-Installation
base_url: https://wiki.genealogy.net

# Neue URL für die MediaWiki-Installation (falls abweichend)
new_url: https://genwiki39.genealogy.net

# Pfad zur SQLite-Datenbankdatei für DjVu-Metadaten
db_path: /home/wf/djvu/genwiki_djvu.db

# Pfad zum Backup-Verzeichnis für DjVu-Dateien
backup_path: /var/www/mediawiki/sites/genwiki.genealogy.net/djvu/backup

# URL-Präfix für die DjVu-Viewer-Anwendung
url_prefix: /djvu-viewer

# Docker-Container-Name für die MediaWiki-Instanz
container_name: genwiki39-mw

# Optional: Pfad zur YAML-Datei für benutzerdefinierte Abfragen (Standard: examples/djvu_queries.yaml)
# queries_path: /path/to/custom_queries.yaml

# Optional: Pfad zum Log-Verzeichnis (Standard: /tmp/djvu-viewer/log im Beispielmodus)
log_path: /home/wf/.djvuviewer/log
```
# Dokumentation
[DjVuViewer Wiki-Dokumentation](https://wiki.bitplan.com/index.php/djvu-viewer)