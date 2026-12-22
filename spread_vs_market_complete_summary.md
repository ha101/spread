# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-23 to 2026-12-15
- Spread observations: 2458

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-23 to 2026-12-15
- Overlap observations: 2458
- Level correlation: 0.1752
- Same-day return correlation: 0.0214
- Next-day return correlation: -0.0447

### Nasdaq Composite

- Overlap window: 2016-12-23 to 2026-12-15
- Overlap observations: 2458
- Level correlation: 0.1543
- Same-day return correlation: 0.0270
- Next-day return correlation: -0.0440

### Dow Jones Industrial Average

- Overlap window: 2016-12-23 to 2026-12-15
- Overlap observations: 2458
- Level correlation: 0.1855
- Same-day return correlation: 0.0062
- Next-day return correlation: -0.0373

### VIX

- Overlap window: 2016-12-23 to 2026-12-15
- Overlap observations: 2458
- Level correlation: -0.0775
- Same-day return correlation: 0.0309
- Next-day return correlation: -0.0140

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
