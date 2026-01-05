# Demos
- [genwiki39-demo](https://genwiki39.genealogy.net/djvu-viewer/)
- [RWTH Aachen demo](https://djvu-viewer.wikidata.dbis.rwth-aachen.de/)

# Documentation
- [DjVu catalog and Viewer](https://wiki.bitplan.com/index.php/djvu-viewer)

# Menu
<img width="1263" height="69" alt="grafik" src="https://github.com/user-attachments/assets/6ca9ec53-d3e9-4026-9fb3-1867ef935c6f" />

# Tarball browser
<img width="1743" height="366" alt="grafik" src="https://github.com/user-attachments/assets/a4eff02e-7089-4442-a5bd-48eff20672f6" />

This table shows **4,788 DjVu files** stored in tarball archives. Each row is one document.

## Column Reference

| Column | What It Shows | Example |
|--------|---------------|---------|
| # | Row number | 1, 2, 3... |
| Wiki | Link to original wiki page | Blue clickable filename |
| New | Link to view in new window | Same filename |
| Tarball | Link to tarball location | Same filename |
| Debug | Magnifying glass = inspect file metadata | 🔍 |
| Filesize | Individual file size (bytes) | 6256607 = ~6MB |
| Pages | Number of pages in document | 1 |
| Date | When file was created | 2017-04-01 |
| Bundled | ✓ = bundled DjVu, blank = indexed | ✓ or empty |
| Tar_size | Size of the tarball containing this file | 70461440 = ~70MB |
| Tar_date | When tarball was created | 2025-02-28 |

- **Click any blue link** → View/download the DjVu file
- **Click 🔍 (Debug)** → See detailed file information
- **Sort columns** → Click column headers with ▼ arrows

# WikiImages browser
<img width="1345" height="289" alt="grafik" src="https://github.com/user-attachments/assets/0aa36807-1493-440b-8eb5-16d4dad4b263" />

# DjvuDebug view


# Configuration 

The DjVu Viewer requires several configuration paths to be set. Below is an example configuration with explanations:

### Example Configuration

```yaml
# wf 2026-01-02
# Path to the directory containing DjVu image tarballs
tarball_path: /var/www/mediawiki/sites/genwiki.genealogy.net/djvu/djvu_images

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
