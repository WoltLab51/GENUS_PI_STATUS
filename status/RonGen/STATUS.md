# GENUS · RonGen

**healthy ✓** · seed `245c21774854f0530a94414f4d8b0f35b62b1c0b` · generated `2026-12-12T02:39:44.122Z`

> Auto-generated public status — aggregate health only, no values, paths, or event detail.

## Health

- events **1977733** · beliefs **9** · experiences **14** · proposals 51 · rules 0 · governance 62
- sealing head `2689ef7ba8dd5b4b…` (event 1977733)

## Self-knowledge

**Calibration** — 2/4 stable judgments held · accuracy **0.5** · discriminates (+0.207) — *does GENUS know that it knows?*

**Learning** — 24/7 forecast paths (predict → self-test → score):

| metric | scored | mean error | skill |
| --- | ---: | ---: | ---: |
| `repo.commits_per_day` | 129 | 8.261 | -0.62 |
| `system.disk_percent` | 47973 | 4.365 | -0.18 |
| `system.temperature` | 47972 | 1.129 | -0.01 |
| `weather.temp_outside` | 1774 | 3.278 | +0.24 |

_skill = how much better than naive (guessing the mean): >0 learned real structure · ~0 the signal is too flat to learn · <0 worse than naive._

## Trend (last days)

| day | events | beliefs | calib. | temp. err |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-06 | 1938024 | 9 | 0.5 | 1.135 |
| 2026-12-07 | 1944633 | 9 | 0.5 | 1.134 |
| 2026-12-08 | 1951261 | 9 | 0.5 | 1.132 |
| 2026-12-09 | 1957867 | 9 | 0.5 | 1.131 |
| 2026-12-10 | 1964494 | 9 | 0.5 | 1.132 |
| 2026-12-11 | 1971105 | 9 | 0.5 | 1.13 |
| 2026-12-12 | 1977733 | 9 | 0.5 | 1.129 |

## Verify it has not been tampered with

The ledger is hash-sealed and externally anchored here. Verify any file in
`anchors/` against the live head — if it matches, the Pi has not rewritten its past:

```
genus ledger anchor verify anchors/genus-anchor-<core>-<event>-<hash>.json
```

