# TODO

## Open

### Escape `*` in script docstrings
- Docstrings of `anonymizeAndSend.py` and `createTransferRequests.py` (`/home/processing/bin/`) contain `/data/site/raw/*/*/*.json`; bare `*` breaks reST. Fix on the Fiona server (e.g. ``` ``...`` ```), then check other docstrings.

### `setup.sh`: detect the Fiona version automatically
- `source/Developer/scripts/setup.sh` sets `FIONA_VERSION` by hand. Read it from `/data/config/config.json` (`jq -r .fiona_version`), stop on error; replace the five loops with one function.

### Two `storectl.sh` scripts on the Fiona server
- `/var/www/html/server/bin/storectl.sh` = wrapper; `/var/www/html/fiona_v<version>/server/bin/storectl.sh` = real script (`storescpd`).
- Document the real one in `scripts/storectl.rst` (mention the wrapper), link it in `setup.sh`, update the tree in `Developer/developer-index.rst` (HTML + LaTeX).
- Check other `server/bin` and `server/utils` scripts for versioned copies.

### Server script `setup-kopiowanie-skryptow-do-home.sh`
- Same changes as in `setup.sh` (version from `config.json`, real `storectl.sh`); one shared script list; consider adding it as `source/Developer/scripts/pack-scripts.sh`.

### Verify glossary entries
- `source/glossary.rst`: confirm DMA, EK, CDRobot, OneConnect.

### Add Migrate to "Specialized applications"
- Banner `fiona-analiza/Landing-page-20261001/migrate.png` (144 DPI) → `source/_static/migrate.png` + description in `source/EndUser/end-user-index.rst`; plan SystemAdmin and Developer parts.

### Figures and diagrams
- English figures; add login diagrams, `createZipFileCmd.php`, `infoForThisStudy.php`.

### Docker containers
- Describe the Docker container work done with Ingrid.

### Update module docs
- Update Exports/Assign modules, individual blocks and block diagrams.

### RewritePixel v2
- Add a description of RewritePixel v2 to the docs and the FAQ page.

### PACS tutorial
- Example/tutorial: how to send data from PACS to Fiona.
