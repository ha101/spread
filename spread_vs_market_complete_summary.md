# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-23 to 2026-12-22
- Spread observations: 2463

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-23 to 2026-12-22
- Overlap observations: 2463
- Level correlation: 0.1765
- Same-day return correlation: 0.0229
- Next-day return correlation: -0.0441

### Nasdaq Composite

- Overlap window: 2016-12-23 to 2026-12-22
- Overlap observations: 2463
- Level correlation: 0.1557
- Same-day return correlation: 0.0285
- Next-day return correlation: -0.0432

### Dow Jones Industrial Average

- Overlap window: 2016-12-23 to 2026-12-22
- Overlap observations: 2463
- Level correlation: 0.1867
- Same-day return correlation: 0.0072
- Next-day return correlation: -0.0367

### VIX

- Overlap window: 2016-12-23 to 2026-12-22
- Overlap observations: 2463
- Level correlation: -0.0774
- Same-day return correlation: 0.0304
- Next-day return correlation: -0.0150

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
