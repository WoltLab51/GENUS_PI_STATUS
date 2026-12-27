# GENUS · RonGen

**healthy ✓** · seed `245c21774854f0530a94414f4d8b0f35b62b1c0b` · generated `2026-12-27T02:39:55.023Z`

> Auto-generated public status — aggregate health only, no values, paths, or event detail.

## Health

- events **2076395** · beliefs **9** · experiences **14** · proposals 59 · rules 0 · governance 70
- sealing head `93d29f49d42eb1cf…` (event 2076395)

## Self-knowledge

**Calibration** — 2/4 stable judgments held · accuracy **0.5** · discriminates (+0.207) — *does GENUS know that it knows?*

**Learning** — 24/7 forecast paths (predict → self-test → score):

| metric | scored | mean error | skill |
| --- | ---: | ---: | ---: |
| `repo.commits_per_day` | 129 | 8.261 | -0.62 |
| `system.disk_percent` | 52293 | 4.531 | -0.23 |
| `system.temperature` | 52292 | 1.114 | -0.01 |
| `weather.temp_outside` | 1780 | 3.297 | +0.24 |

_skill = how much better than naive (guessing the mean): >0 learned real structure · ~0 the signal is too flat to learn · <0 worse than naive._

## Trend (last days)

| day | events | beliefs | calib. | temp. err |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-21 | 2036734 | 9 | 0.5 | 1.12 |
| 2026-12-22 | 2043344 | 9 | 0.5 | 1.118 |
| 2026-12-23 | 2049933 | 9 | 0.5 | 1.117 |
| 2026-12-24 | 2056546 | 9 | 0.5 | 1.117 |
| 2026-12-25 | 2063159 | 9 | 0.5 | 1.116 |
| 2026-12-26 | 2069749 | 9 | 0.5 | 1.115 |
| 2026-12-27 | 2076395 | 9 | 0.5 | 1.114 |

## Verify it has not been tampered with

The ledger is hash-sealed and externally anchored here. Verify any file in
`anchors/` against the live head — if it matches, the Pi has not rewritten its past:

```
genus ledger anchor verify anchors/genus-anchor-<core>-<event>-<hash>.json
```

