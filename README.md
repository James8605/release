# release

This repo is used to host files.

## Daily brief editions

FrameFlow's Daily brief (media-factory, Studio → Daily brief) publishes the DayDayUp app's daily editions here as **prereleases**, so the repository's "Latest" release stays on whatever else it hosts:

- `daily-YYYY-MM-DD` — one edition: `edition.json` and its pictures (`world-01.jpg`, `world-01-thumb.jpg`, …). A day published again gets `daily-YYYY-MM-DD-2`, and the earlier revision is deleted.
- `daily-index` — `index.json`, the list of editions the app reads first:
  `https://github.com/James8605/release/releases/download/daily-index/index.json`

These releases are written by FrameFlow and pruned after the number of days set on its page; edit them there rather than here. Other releases in this repository (such as `soundfonts-v1`) are never touched.
