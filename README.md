# Vel'OH data collector

[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=luxembourg-bike-share)

Collects one snapshot per minute of Luxembourg's Vel'OH bike-sharing stations,
plus the weather at the same moment, and commits them to `data/`.

The collector runs in GitHub Actions (`.github/workflows/collect.yml`): each run
collects for about three hours, commits every 30 minutes and then starts its
own successor. The 15-minute schedule only restarts the chain if it breaks.

## Files

- `data/snapshots-YYYY-Www.ndjson`: the current ISO week, one JSON line per minute.
- `data/snapshots-*.ndjson.gz`: finished weeks (gzipped at the start of the next run).
- `data/stations.json`: station list with capacities.
- `data/recent.json`: the last 24 hours thinned to 10-minute steps.

The line format is documented at the top of `collector/collect.mjs`.

## Sources

- Station status: JCDecaux / Cyclocity GBFS v3 feed for Luxembourg (`api.cyclocity.fr`).
- Measured weather: METAR for Luxembourg Findel airport (ELLX), via aviationweather.gov.
- Model weather: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).

Run locally with Node 24: `node collector/collect.mjs` (one snapshot) or
`node collector/collect.mjs --loop 60` (every minute).
