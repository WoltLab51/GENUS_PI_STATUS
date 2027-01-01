# GENUS · RonGen

**healthy ✓** · seed `245c21774854f0530a94414f4d8b0f35b62b1c0b` · generated `2027-01-01T02:39:57.178Z`

> Auto-generated public status — aggregate health only, no values, paths, or event detail.

## Health

- events **2109925** · beliefs **9** · experiences **14** · proposals 61 · rules 0 · governance 72
- sealing head `645648a1ea3c1221…` (event 2109942)

## Self-knowledge

**Calibration** — 2/4 stable judgments held · accuracy **0.5** · discriminates (+0.207) — *does GENUS know that it knows?*

**Learning** — 24/7 forecast paths (predict → self-test → score):

| metric | scored | mean error | skill |
| --- | ---: | ---: | ---: |
| `repo.commits_per_day` | 129 | 8.261 | -0.62 |
| `system.disk_percent` | 53733 | 4.577 | -0.23 |
| `system.temperature` | 53732 | 1.108 | -0.01 |
| `weather.temp_outside` | 1825 | 3.421 | +0.25 |

_skill = how much better than naive (guessing the mean): >0 learned real structure · ~0 the signal is too flat to learn · <0 worse than naive._

## Trend (last days)

| day | events | beliefs | calib. | temp. err |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-26 | 2069749 | 9 | 0.5 | 1.115 |
| 2026-12-27 | 2076395 | 9 | 0.5 | 1.114 |
| 2026-12-28 | 2083005 | 9 | 0.5 | 1.112 |
| 2026-12-29 | 2089658 | 9 | 0.5 | 1.111 |
| 2026-12-30 | 2096343 | 9 | 0.5 | 1.11 |
| 2026-12-31 | 2103100 | 9 | 0.5 | 1.109 |
| 2027-01-01 | 2109925 | 9 | 0.5 | 1.108 |

## Verify it has not been tampered with

The ledger is hash-sealed and externally anchored here. Verify any file in
`anchors/` against the live head — if it matches, the Pi has not rewritten its past:

```
genus ledger anchor verify anchors/genus-anchor-<core>-<event>-<hash>.json
```

