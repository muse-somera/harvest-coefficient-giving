# Harvest Record — Coefficient Giving

- **Site harvested:** coefficientgiving.org (Coefficient Giving)
- **Harvest date:** September 23, 2026
- **Harvested by:** Keya Somera
- **Method:** Full site scrape — every reachable page saved as HTML, every
  linked document (PDFs and other files) downloaded, and a link index built
  across all pages.
- **Repository published:** December 28, 2026, as part of the Harvest Archive
  project (one public GitHub repository per harvest, preserved because source
  material "goes missing").

## Counts

| Part | Files | Notes |
|---|---|---|
| `harvest/pages/` | 2,003 | HTML pages, matching `pages.csv` (2,003 rows) |
| `harvest/docs/` | 1,825 | Linked documents, matching `docs.csv` (1,825 rows); stored via Git LFS |
| `harvest/links.csv` | 103,764 rows | Link index across all harvested pages |
| **Total size** | **2,540,643,856 bytes (≈2.54 GB)** | Whole `harvest/` tree as published, CSV indexes included |

## Integrity

`MANIFEST.sha256` lists the SHA-256 of every file in the repository as
published. The harvester's own per-file hashes are also preserved in
`pages.csv` and `docs.csv` (`sha256` column) and were cross-checked against
the published files before upload.
