# Bot Hub
Installable web app (PWA) listing everything Andy's bots have built. Static site on GitHub Pages.

Update links by editing `links.json` only (items array; set `updated` to the current Sydney time as ISO 8601 with +11:00 offset). Commit to `main`; Pages redeploys in about a minute.
Each item: id, group (money|home|health|travel|research), name, desc, bot, type (Website|Google Sheet|Doc|PDF|Folder|Library Page|Map), url, optional `match` (hint for where to find newer versions).
