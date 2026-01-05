# Demos
- [genwiki39-demo](https://genwiki39.genealogy.net/djvu-viewer/)
- [RWTH Aachen demo](https://djvu-viewer.wikidata.dbis.rwth-aachen.de/)

# Documentation
- [DjVu catalog and Viewer](https://wiki.bitplan.com/index.php/djvu-viewer)

# Menu
<img width="1263" height="69" alt="grafik" src="https://github.com/user-attachments/assets/6ca9ec53-d3e9-4026-9fb3-1867ef935c6f" />
# Tarball browser
# WikiImages browser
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
