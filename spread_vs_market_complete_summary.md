# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-16 to 2026-12-15
- Spread observations: 2463

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-16 to 2026-12-15
- Overlap observations: 2463
- Level correlation: 0.1769
- Same-day return correlation: 0.0214
- Next-day return correlation: -0.0448

### Nasdaq Composite

- Overlap window: 2016-12-16 to 2026-12-15
- Overlap observations: 2463
- Level correlation: 0.1561
- Same-day return correlation: 0.0270
- Next-day return correlation: -0.0440

### Dow Jones Industrial Average

- Overlap window: 2016-12-16 to 2026-12-15
- Overlap observations: 2463
- Level correlation: 0.1874
- Same-day return correlation: 0.0063
- Next-day return correlation: -0.0373

### VIX

- Overlap window: 2016-12-16 to 2026-12-15
- Overlap observations: 2463
- Level correlation: -0.0758
- Same-day return correlation: 0.0310
- Next-day return correlation: -0.0140

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
