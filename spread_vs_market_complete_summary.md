# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-22 to 2026-12-15
- Spread observations: 2459

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-22 to 2026-12-15
- Overlap observations: 2459
- Level correlation: 0.1755
- Same-day return correlation: 0.0214
- Next-day return correlation: -0.0447

### Nasdaq Composite

- Overlap window: 2016-12-22 to 2026-12-15
- Overlap observations: 2459
- Level correlation: 0.1547
- Same-day return correlation: 0.0270
- Next-day return correlation: -0.0439

### Dow Jones Industrial Average

- Overlap window: 2016-12-22 to 2026-12-15
- Overlap observations: 2459
- Level correlation: 0.1858
- Same-day return correlation: 0.0062
- Next-day return correlation: -0.0372

### VIX

- Overlap window: 2016-12-22 to 2026-12-15
- Overlap observations: 2459
- Level correlation: -0.0771
- Same-day return correlation: 0.0309
- Next-day return correlation: -0.0140

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
