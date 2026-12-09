# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-09 to 2026-12-01
- Spread observations: 2458

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-09 to 2026-12-01
- Overlap observations: 2458
- Level correlation: 0.1701
- Same-day return correlation: 0.0176
- Next-day return correlation: -0.0482

### Nasdaq Composite

- Overlap window: 2016-12-09 to 2026-12-01
- Overlap observations: 2458
- Level correlation: 0.1496
- Same-day return correlation: 0.0235
- Next-day return correlation: -0.0470

### Dow Jones Industrial Average

- Overlap window: 2016-12-09 to 2026-12-01
- Overlap observations: 2458
- Level correlation: 0.1811
- Same-day return correlation: 0.0019
- Next-day return correlation: -0.0407

### VIX

- Overlap window: 2016-12-09 to 2026-12-01
- Overlap observations: 2458
- Level correlation: -0.0761
- Same-day return correlation: 0.0354
- Next-day return correlation: -0.0118

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
