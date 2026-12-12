# Provenance: Hawaii 2025 Regular Session

This repo is the archive of one finished legislative session: **Hawaii 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-17 to 2025-05-02). It holds only that session's folder:

    country:us/state:hi/sessions/2025/

| | |
|---|---|
| Bills | 4,705 (4,704 when built + GM21 from the catch-up below) |
| Files | 11,534 (11,532 when built + 2 from the catch-up below) |
| Bills with roll-call votes | 2,124 |
| OpenStates' count when copied | 4,705 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/hi-legislation-scraper`](https://github.com/govbot-history/hi-legislation-scraper) |
| Source commit | [`d9f2a6c7d97cda45576f91ff1904f7ef923fa48d`](https://github.com/govbot-history/hi-legislation-scraper/tree/d9f2a6c7d97cda45576f91ff1904f7ef923fa48d) (2026-01-20T08:25:11+00:00) |
| Built on | 2026-11-29 |
| Catch-up correction | 2026-12-12, from [`govbot-data/hi-2025`](https://github.com/govbot-data/hi-2025) (see below) |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/hi/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`27ee8a42253c2d55c18ce97b36779dc29caac2fa`](https://github.com/chihacknight/govbot/tree/27ee8a42253c2d55c18ce97b36779dc29caac2fa)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (241 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

**Catch-up correction (2026-12-12).** This session was scraped once more after it was built, on 2026-12-08.
One bill that scrape found and this copy lacked, GM21, was added in one commit from
[`govbot-data/hi-2025`](https://github.com/govbot-data/hi-2025) main `fd263213`. Nothing already here changed.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
