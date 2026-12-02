# KHL Webcaster Scraper

Standalone Python CLI for the public KHL Webcaster mobile API. It collects KHL game schedules and available match detail data, including team and player match stats, goals, penalties, lineups, venue, and officials.

Direct requests to the khl.ru REST endpoints may be blocked with HTTP 403. This project uses the public Webcaster API instead. The alternate feed does not include shot-by-shot play-by-play.

## Install

Requires Python 3.10 or later.

```bash
python -m pip install .
```

## Run

Download the 2026/27 regular-season schedule and match data:

```bash
khl-scraper --season 2027 --stage regular --out data/2026-27
```

For a quick check, download up to five completed games:

```bash
khl-scraper --season 2027 --played-only --limit 5 --out data/sample
```

The season is its end year (`2027` means 2026/27). Use `--stage playoff` for playoffs. Data is saved as `schedule.csv`, `schedule_raw.json`, and `games/<khl-game-id>.json`. Generated data is ignored by Git.

## Source

- KHL Webcaster API: <https://khl.api.webcaster.pro/api/khl_mobile/data.json?locale=en>
- Endpoint reference: <https://py.sportsdataverse.org/docs/khl/reference/khl_webcaster>

Use the source website's terms and applicable data rights. This repository contains the scraper, not a redistributed copy of the source dataset.

