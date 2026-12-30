# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-30 to 2026-12-29
- Spread observations: 2463

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-30 to 2026-12-29
- Overlap observations: 2463
- Level correlation: 0.1759
- Same-day return correlation: 0.0228
- Next-day return correlation: -0.0443

### Nasdaq Composite

- Overlap window: 2016-12-30 to 2026-12-29
- Overlap observations: 2463
- Level correlation: 0.1551
- Same-day return correlation: 0.0284
- Next-day return correlation: -0.0435

### Dow Jones Industrial Average

- Overlap window: 2016-12-30 to 2026-12-29
- Overlap observations: 2463
- Level correlation: 0.1859
- Same-day return correlation: 0.0071
- Next-day return correlation: -0.0369

### VIX

- Overlap window: 2016-12-30 to 2026-12-29
- Overlap observations: 2463
- Level correlation: -0.0787
- Same-day return correlation: 0.0306
- Next-day return correlation: -0.0146

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
