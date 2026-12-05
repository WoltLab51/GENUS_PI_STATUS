# GENUS · RonGen

**healthy ✓** · seed `245c21774854f0530a94414f4d8b0f35b62b1c0b` · generated `2026-12-05T02:39:40.058Z`

> Auto-generated public status — aggregate health only, no values, paths, or event detail.

## Health

- events **1931412** · beliefs **9** · experiences **14** · proposals 51 · rules 0 · governance 62
- sealing head `4bde7bbbf11e8746…` (event 1931412)

## Self-knowledge

**Calibration** — 2/4 stable judgments held · accuracy **0.5** · discriminates (+0.207) — *does GENUS know that it knows?*

**Learning** — 24/7 forecast paths (predict → self-test → score):

| metric | scored | mean error | skill |
| --- | ---: | ---: | ---: |
| `repo.commits_per_day` | 129 | 8.261 | -0.62 |
| `system.disk_percent` | 45957 | 4.272 | -0.15 |
| `system.temperature` | 45956 | 1.136 | -0.01 |
| `weather.temp_outside` | 1768 | 3.243 | +0.25 |

_skill = how much better than naive (guessing the mean): >0 learned real structure · ~0 the signal is too flat to learn · <0 worse than naive._

## Trend (last days)

| day | events | beliefs | calib. | temp. err |
| --- | ---: | ---: | ---: | ---: |
| 2026-11-29 | 1891626 | 9 | 0.5 | 1.143 |
| 2026-11-30 | 1898282 | 9 | 0.5 | 1.142 |
| 2026-12-01 | 1904924 | 9 | 0.5 | 1.14 |
| 2026-12-02 | 1911553 | 9 | 0.5 | 1.139 |
| 2026-12-03 | 1918170 | 9 | 0.5 | 1.138 |
| 2026-12-04 | 1924801 | 9 | 0.5 | 1.137 |
| 2026-12-05 | 1931412 | 9 | 0.5 | 1.136 |

## Verify it has not been tampered with

The ledger is hash-sealed and externally anchored here. Verify any file in
`anchors/` against the live head — if it matches, the Pi has not rewritten its past:

```
genus ledger anchor verify anchors/genus-anchor-<core>-<event>-<hash>.json
```

