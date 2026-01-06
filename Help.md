[Deutsche Hilfe](Hilfe)
# Demos
- [genwiki39-demo](https://genwiki39.genealogy.net/djvu-viewer/)
- [RWTH Aachen demo](https://djvu-viewer.wikidata.dbis.rwth-aachen.de/)

# Documentation
- [DjVu catalog and Viewer](https://wiki.bitplan.com/index.php/djvu-viewer)

# DjVu viewer
<img width="1157" height="558" alt="grafik" src="https://github.com/user-attachments/assets/e621af73-2f7f-408b-b165-18743445bf35" />

## Navigation Controls 

| Icon | Function | Description |
|------|----------|-------------|
| ⬅️ | **Return** | Go back to wiki|
| ⏮️ | **First Page** | Jump to page 1 |
| ⏪ | **Previous 10 Pages** | Skip backward quickly |
| ◀️ | **Previous Page** | Go back one page |
| `1 ▼ / 39` | **Page Selector** | Current page dropdown (page 1 of 39 total) |
| ▶️ | **Next Page** | Advance one page |
| ⏩ | **Next 10 Pages** | Skip forward quickly |
| ⏭️ | **Last Page** | Jump to page 39 |
| ⬇️ | **Download page** | Download the current document png |
| 📦 | **Download package** | Download the complete tar/zip file|
| ❓ | **Help** | Open documentation/guide |

# DjVu Mediawiki issue
DjVu files are not properly displayed any more on MediaWiki 1.39+ Wikis if the DjVu files is in indexed mode / unbundled which means it consists of multiple files that need to be loaded for display. Due to the change in the image handling API of the MediaWiki
software this does not work any more and the preview is awkwardly displayed with 0x0 pixels.

<img width="600" height="121" alt="grafik" src="https://github.com/user-attachments/assets/5c407caf-ba68-42b1-8196-cf5c9a8696ba" />

see [Wikimedia phabricator #T301291](https://phabricator.wikimedia.org/T301291#11490928)

# DjVu catalog
## Menu
### anyonymous
<img width="1065" height="57" alt="grafik" src="https://github.com/user-attachments/assets/ef8ba364-7399-4b68-a746-d939f27b651f" />

### Menu Items (Left to Right)

| Icon | Label | Purpose |
|------|-------|---------|
| ☰ | *(Menu)* | Toggle sidebar or mobile menu |
| 🏠 | **HOME** | Return to main dashboard |
| ⚙️ | **SETTINGS** | Configure app preferences and options |
| 👤 | **?** | User account menu or login status |
| 📋 | **DJVU ARCHIVES** | Browse/download packaged zip/tar DjVu archives |
| 🖼️ | **DJVU WIKI IMAGES** | Online fetch DjVu image file list from wiki  |
| ⚙️ | **GITHUB** | Link to source code repository |
| 💬 | **CHAT** | Participate in chat/discussion |
| ❓ | **HELP** | Open this help documentation |
| ℹ️ | **ABOUT** | App version and more links |


### logged in 
<img width="1271" height="63" alt="grafik" src="https://github.com/user-attachments/assets/b49811d0-ee51-4b14-b466-5c86f4ad099c" />


## Archive browser
<img width="1743" height="366" alt="grafik" src="https://github.com/user-attachments/assets/a4eff02e-7089-4442-a5bd-48eff20672f6" />

This table shows **4,288 DjVu files** stored in zip/tar archives. Each row is one document.

### Column Reference

| Column | What It Shows | Example |
|--------|---------------|---------|
| # | Row number | 1, 2, 3... |
| Wiki | Link to original wiki page | Blue clickable filename |
| New | Link to migration wiki | Same filename |
| Package | Link to DjVu-Viewer | Same filename |
| Debug | Magnifying glass = inspect file metadata | 🔍 |
| Filesize | Individual file size (bytes) | 6256607 = ~6MB |
| Pages | Number of pages in document | 1 |
| Date | When file was created | 2017-04-01 |
| Bundled | ✓ = bundled DjVu, blank = indexed | ✓ or empty |
| Package_size | Size of the archive zip/tar containing this file | 70461440 = ~70MB |
| Package_date | When archive was created | 2025-02-28 |

- **Click any blue link** → View/download the DjVu file
- **Click 🔍 (Debug)** → See detailed file information
- **Sort columns** → Click column headers with ▼ arrows

### Filter
<img width="164" height="117" alt="grafik" src="https://github.com/user-attachments/assets/c5216f12-0c2d-446d-b56b-4352647d4735" />

Specify [AG-Grid filter options](https://www.ag-grid.com/javascript-data-grid/filtering/)


## WikiImages browser
<img width="1345" height="289" alt="grafik" src="https://github.com/user-attachments/assets/0aa36807-1493-440b-8eb5-16d4dad4b263" />

This view **queries the configure MediaWiki wikis in real-time** to fetch DjVu file metadata directly from their API. It's different from the archive catalog view.

### Top Controls

| Control | Purpose | Example |
|---------|---------|---------|
| **Wiki dropdown** | Select which MediaWiki site to query | `https://wiki.genealogy.net` |
| **Limit dropdown** | Max number of results to fetch | `100` |
| **🔄 Refresh button** | Re-fetch data from the API | Click to reload |

### Status Bar
```
Fetching from MediaWiki 200/100
```
- **200** = Total DjVu files fetched from the wiki
- **/100** = Limited to 100 results (based on "Limit" setting)

### Table Columns

| Column | What It Shows | Example |
|--------|---------------|---------|
| # | Row number | 1, 2, 3 |
| Wiki | Link to original wiki page | Blue filename link |
| New | Link to open in new window | Same filename |
| Package | Link to tar/zip location | Same filename |
| Debug | 🔍 Inspect file metadata | Magnifying glass icon |
| Size | File size in bytes | 5489, 838675 |
| Pages | Number of pages | 1 |
| Timestamp | When file was **uploaded to wiki** | 2007-12-21T16:50:55Z |
| User | Wiki username who uploaded | VoDe1963, MLCarl3 |

## DjvuDebug view
<img width="907" height="564" alt="grafik" src="https://github.com/user-attachments/assets/699d768c-243e-4bf1-b38c-781ceb8bd978" />
The `DjVuDebug` interface provides a control panel for diagnosing and fixing DjVu file issues on MediaWiki installations, specifically addressing the "0x0 pixels" or missing thumbnail errors caused by unbundled (indirect/indexed) files.
### Bundle Button (Archive Icon)
The **Bundle** button 
<img width="49" height="33" alt="grafik" src="https://github.com/user-attachments/assets/13aa2214-0d65-4c5d-9537-b31830f85eaf" />
is the primary repair tool.

*   **Function:** Automatically converts an "Indirect/Indexed" DjVu file into a "Bundled" format.
*   **Why use it?** Newer MediaWiki versions no longer support unbundled DjVu files reliably. If a file displays as 0 pages or 0x0 dimensions, it requires bundling.
*   **Process:**
    1.  **Backup:** It first creates a ZIP backup of the original file structure (saved to the server's backup directory).
    2.  **Convert:** It runs `djvmcvt -b` to merge all indirect page files into a single bundled `.djvu` file.
    3.  **Remove:** It removes superflous subfiles which may be dozens, hundreds or thousand of unneeded files
    3.  **Replace:** It replaces the original file with the new bundled version.
    4.  **Refresh:** It executes a Docker command (if configured) to refresh the MediaWiki image metadata, instantly fixing the display on the wiki.

<details>
<summary><strong>Bundling Script Overwiew</strong></summary>

Behind the scenes, the tool executes the these steps which alternatively may be generated to run as as standalone bash script

```bash
#!/bin/bash
# 1. Create backup ZIP
zip -j backup.zip original.djvu page_files*.djvu

# 2. Convert to bundled format
djvmcvt -b "original.djvu" "bundled_temp.djvu"

# 3. Replace and cleanup
mv "bundled_temp.djvu" "original.djvu"

# 4. Trigger MediaWiki Metadata Refresh
php maintenance/refreshImageMetadata.php --force --mime=image/vnd.djvu ...
```
</details>

### File Status Indicators
The interface displays the current state of the file to help you decide if bundling is necessary.

| Indicator | Description |
| :--- | :--- |
| **Format** | Shows **Independent/Bundled** (Good) or **Indirect/Indexed** (Needs Bundling). |
| **Pages (Doc vs Dir)** | Mismatches here indicate file corruption or detached page files. |
| **Bundled Checkbox** | Located in the "Bundling State" card. Checked ✅ if the file is already valid. |

### Debug Grid
A detailed table listing every page within the DjVu document.
*   **Status** (✅/❌): Indicates if specific pages are corrupt.
*   **View/PNG:** Direct links to view specific pages or download them as PNGs for testing.


## How to Fix a Broken DjVu

1.  Navigate to the **DjVu Debug** page for the problematic file.
2.  Check the **Format** field. If it says "Indirect/Indexed", the file requires repair.
3.  Click the **Bundle** button ( 📦 ) in the top toolbar.
4.  Wait for the progress notification. The tool will:
    *   Create a backup.
    *   Convert the file.
    *   Reload the metadata.
5.  Refresh the page using the **Refresh** button ( 🔄 ). The Format should now read "Bundled".

## Configuration 

The DjVu Viewer requires several configuration paths to be set. Below is an example configuration with explanations:
The configuration is placed in $HOME/.djvuviewer/config.yaml

### Example Configuration

```yaml
# wf 2026-01-02
# Path to the directory containing DjVu image packages in zip / tar format
package_path: /var/www/mediawiki/sites/genwiki.genealogy.net/djvu/djvu_images

# Path to the MediaWiki images directory
images_path: /var/www/mediawiki/sites/genwiki.genealogy.net/images

# Base URL of the MediaWiki installation
base_url: https://wiki.genealogy.net

# New URL for the MediaWiki installation (if different)
new_url: https://genwiki39.genealogy.net

# Path to the SQLite database file for DjVu metadata
db_path: /home/wf/djvu/genwiki_djvu.db

# Path to the backup directory for DjVu files
backup_path: /var/www/mediawiki/sites/genwiki.genealogy.net/djvu/backup

# URL prefix for the DjVu viewer application
url_prefix: /djvu-viewer

# Docker container name for the MediaWiki instance
container_name: genwiki39-mw

# Optional: Path to custom queries YAML file (defaults to examples/djvu_queries.yaml)
# queries_path: /path/to/custom_queries.yaml

# Optional: Path to log directory (defaults to /tmp/djvu-viewer/log in example mode)
log_path: /home/wf/.djvuviewer/log

# Documentation
[DjVuViewer wiki documentation](https://wiki.bitplan.com/index.php/djvu-viewer)
