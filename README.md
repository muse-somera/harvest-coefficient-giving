# Harvest Archive — Coefficient Giving

A preservation harvest of **coefficientgiving.org** and the documents it links to,
captured by **Keya Somera** on **September 23, 2026**.

## Why this exists

Web pages and the documents behind them get edited, moved, and deleted — things
"just go missing." This repository is a public evidence shelf: a raw, dated
snapshot of a website as it stood on the harvest date, kept so that citations
to it can be checked against what was actually there.

## Contents

```
harvest/
  pages/     2,003 saved HTML pages from coefficientgiving.org
  docs/      1,825 linked documents (PDFs and other files), served via Git LFS
  pages.csv  Index of pages: source URL, title, saved filename, SHA-256, HTTP status
  docs.csv   Index of documents: source URL, found-on page, filename, bytes, SHA-256
  links.csv  Every link found across the harvested pages (103,764 entries)
MANIFEST.sha256  SHA-256 of every file in this repository
HARVEST.md       Harvest date, method, counts, and size
```

## How to cite a file

Every file has a stable URL in this repository, e.g.
`https://github.com/muse-somera/harvest-coefficient-giving/blob/main/harvest/pages/<filename>`.
Cite the repository file **together with** the original source URL recorded for
it in `pages.csv` / `docs.csv`, and the harvest date (September 23, 2026), so a
reader can see both where the capture lives and where it came from.

## Disclaimer

These are **raw captures, preserved as found**. Nothing in this archive has been
research-verified, endorsed, or vouched for by the archivist; inclusion is not a
claim that any content is accurate. The harvest is a snapshot of what the site
served on the harvest date — no more, no less.

Part of an ongoing archive project preserving website harvests as public GitHub
repositories — one repository per harvest.
