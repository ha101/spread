# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-19 to 2026-12-15
- Spread observations: 2462

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-19 to 2026-12-15
- Overlap observations: 2462
- Level correlation: 0.1766
- Same-day return correlation: 0.0215
- Next-day return correlation: -0.0447

### Nasdaq Composite

- Overlap window: 2016-12-19 to 2026-12-15
- Overlap observations: 2462
- Level correlation: 0.1558
- Same-day return correlation: 0.0270
- Next-day return correlation: -0.0439

### Dow Jones Industrial Average

- Overlap window: 2016-12-19 to 2026-12-15
- Overlap observations: 2462
- Level correlation: 0.1870
- Same-day return correlation: 0.0063
- Next-day return correlation: -0.0372

### VIX

- Overlap window: 2016-12-19 to 2026-12-15
- Overlap observations: 2462
- Level correlation: -0.0760
- Same-day return correlation: 0.0309
- Next-day return correlation: -0.0141

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
