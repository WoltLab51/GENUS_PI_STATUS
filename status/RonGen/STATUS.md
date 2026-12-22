# GENUS · RonGen

**healthy ✓** · seed `245c21774854f0530a94414f4d8b0f35b62b1c0b` · generated `2026-12-22T02:39:52.452Z`

> Auto-generated public status — aggregate health only, no values, paths, or event detail.

## Health

- events **2043344** · beliefs **9** · experiences **14** · proposals 52 · rules 0 · governance 63
- sealing head `fc8abd2f305c35b9…` (event 2043346)

## Self-knowledge

**Calibration** — 2/4 stable judgments held · accuracy **0.5** · discriminates (+0.207) — *does GENUS know that it knows?*

**Learning** — 24/7 forecast paths (predict → self-test → score):

| metric | scored | mean error | skill |
| --- | ---: | ---: | ---: |
| `repo.commits_per_day` | 129 | 8.261 | -0.62 |
| `system.disk_percent` | 50853 | 4.479 | -0.21 |
| `system.temperature` | 50852 | 1.118 | -0.01 |
| `weather.temp_outside` | 1779 | 3.296 | +0.24 |

_skill = how much better than naive (guessing the mean): >0 learned real structure · ~0 the signal is too flat to learn · <0 worse than naive._

## Trend (last days)

| day | events | beliefs | calib. | temp. err |
| --- | ---: | ---: | ---: | ---: |
| 2026-12-16 | 2004092 | 9 | 0.5 | 1.126 |
| 2026-12-17 | 2010313 | 9 | 0.5 | 1.126 |
| 2026-12-18 | 2016931 | 9 | 0.5 | 1.124 |
| 2026-12-19 | 2023540 | 9 | 0.5 | 1.123 |
| 2026-12-20 | 2030122 | 9 | 0.5 | 1.121 |
| 2026-12-21 | 2036734 | 9 | 0.5 | 1.12 |
| 2026-12-22 | 2043344 | 9 | 0.5 | 1.118 |

## Verify it has not been tampered with

The ledger is hash-sealed and externally anchored here. Verify any file in
`anchors/` against the live head — if it matches, the Pi has not rewritten its past:

```
genus ledger anchor verify anchors/genus-anchor-<core>-<event>-<hash>.json
```

