# Kleinanzeigen Deals

This repository contains the generated static site published at
https://tallerlei.github.io/kleinanzeigen-deals/.

## Source

The page is generated from
[Tallerlei/kleinanzeigen-scraper](https://github.com/Tallerlei/kleinanzeigen-scraper).
Do not edit the generated HTML, CSS, or JavaScript in this repository directly;
changes to the page are made in `kleinanzeigen-scraper/webapp`.

## Publishing

The source repository's GitHub Actions workflows build a static snapshot and
push it to this repository's `gh-pages` branch. The published snapshot contains
listing data derived from Google Sheets or the KAS backend, but no credentials.

To update the site without running a new scrape, use the **Publish page (no
scrape)** workflow in the source repository.
