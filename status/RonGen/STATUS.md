# GENUS · RonGen

**healthy ✓** · seed `245c21774854f0530a94414f4d8b0f35b62b1c0b` · generated `2026-11-29T02:39:37.852Z`

> Auto-generated public status — aggregate health only, no values, paths, or event detail.

## Health

- events **1891626** · beliefs **9** · experiences **14** · proposals 50 · rules 0 · governance 61
- sealing head `f8795233ee018e97…` (event 1891626)

## Self-knowledge

**Calibration** — 2/4 stable judgments held · accuracy **0.5** · discriminates (+0.207) — *does GENUS know that it knows?*

**Learning** — 24/7 forecast paths (predict → self-test → score):

| metric | scored | mean error | skill |
| --- | ---: | ---: | ---: |
| `repo.commits_per_day` | 129 | 8.261 | -0.62 |
| `system.disk_percent` | 44229 | 4.182 | -0.12 |
| `system.temperature` | 44228 | 1.143 | -0.00 |
| `weather.temp_outside` | 1767 | 3.236 | +0.25 |

_skill = how much better than naive (guessing the mean): >0 learned real structure · ~0 the signal is too flat to learn · <0 worse than naive._

## Trend (last days)

| day | events | beliefs | calib. | temp. err |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-23 | 1851550 | 9 | 0.5 | 1.148 |
| 2026-11-24 | 1858277 | 9 | 0.5 | 1.147 |
| 2026-11-25 | 1864984 | 9 | 0.5 | 1.146 |
| 2026-11-26 | 1871675 | 9 | 0.5 | 1.144 |
| 2026-11-27 | 1878339 | 9 | 0.5 | 1.144 |
| 2026-11-28 | 1884991 | 9 | 0.5 | 1.144 |
| 2026-11-29 | 1891626 | 9 | 0.5 | 1.143 |

## Verify it has not been tampered with

The ledger is hash-sealed and externally anchored here. Verify any file in
`anchors/` against the live head — if it matches, the Pi has not rewritten its past:

```
genus ledger anchor verify anchors/genus-anchor-<core>-<event>-<hash>.json
```

