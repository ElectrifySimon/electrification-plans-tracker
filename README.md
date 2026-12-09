<p align="center">
  <img src="assets/logo.png" alt="" width="72" height="72">
</p>

<h1 align="center">National Electrification Plans Tracker</h1>

<p align="center">National electrification instruments, tracked to COP31.</p>

<p align="center">
  <a href="https://electrifysimon.github.io/electrification-plans-tracker/"><img alt="live" src="https://img.shields.io/badge/live-open-FFB020?style=flat-square&labelColor=3A434E"></a>
  <img alt="licence" src="https://img.shields.io/badge/licence-MIT-2A323C?style=flat-square&labelColor=3A434E">
  <img alt="stack" src="https://img.shields.io/badge/static%20page-2A323C?style=flat-square&labelColor=3A434E">
  <img alt="last commit" src="https://img.shields.io/github/last-commit/ElectrifySimon/electrification-plans-tracker?style=flat-square&color=2A323C&labelColor=3A434E">
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="National Electrification Plans Tracker" width="900">
</p>

Seventeen national plans, roadmaps and strategies published in the run-up to COP31, collected on one page that sorts and searches them. Ten countries had published a 2026 instrument as of 20 November 2026, three of those are energy access plans for Zambia, Ethiopia and Mozambique, and one is a regional instrument, the EU Electrification Action Plan. Six watchlist entries record countries where a plan is in preparation, where an older plan exists but no new one, or where none was found.

| Field | Value |
|---|---|
| What it is | Tracker of national electrification plans, roadmaps and strategies |
| Entries | 17 as of 20 November 2026 |
| Published | 10 countries, including 3 energy access plans, plus 1 regional instrument |
| Watchlist | 6 countries, flagged by state |
| Evidence | Every entry carries its source and a PDF link |
| Live page | https://electrifysimon.github.io/electrification-plans-tracker/ |
| Build | `python3 build.py` |
| Server | None; the page is static |

## Interface

Each row carries the country, the instrument, its date and a link to the source document, and the table sorts by column and filters as you type. Watchlist rows are marked by state, so a reader can separate a published plan from one still in preparation, and the count at the top follows the filtered set.

## Data sources

Entries and their sources live in the page build, and each one links to the PDF it came from, which makes the tracker auditable line by line. No source is quoted without a link, and a country enters the watchlist only when a search of official publications found no qualifying instrument.

## Local build

```bash
python3 build.py
```

## Constraints

A snapshot of 20 November 2026 sets the count, which moves as governments publish. A watchlist entry means no plan was found, not that none exists, and a plan announced without a published document does not enter. Inclusion requires a national instrument that a reader can open, so a subnational plan does not qualify and an announcement without a document waits.

## Licence

The code in this repository is MIT licensed; see LICENSE. Third-party data republished here remains subject to the terms of its original publisher, and those terms, not the MIT licence, govern its reuse.
