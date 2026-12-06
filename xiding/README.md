# Xiding photos

These WebP previews are a snapshot of the Xiding photos selected from the live Showgaga favorites. Read [index.json](index.json) to search by `labels`, browse [photos/](photos/), or download the file using the asset's relative `path`.

| Catalog field | Meaning |
| --- | --- |
| `selectedAt` | Time the live selection was read, in UTC |
| `selectedEntries` | Number of gallery favorites represented in the snapshot |
| `id`, `path` | Stable identifier and relative file path for one unique preview |
| `width`, `height`, `bytes`, `sha256` | Dimensions in pixels, file size, and fingerprint of the published preview |
| `labels` | Broad search hints derived from gallery metadata. Inspect the image before reuse. |
| Asset `selectedEntries` | Number of selected gallery records that share these exact preview bytes |

Previews are up to 1,280 pixels wide. Identical previews share one file.
