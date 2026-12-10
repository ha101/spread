# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-12 to 2026-12-08
- Spread observations: 2462

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-12 to 2026-12-08
- Overlap observations: 2462
- Level correlation: 0.1773
- Same-day return correlation: 0.0187
- Next-day return correlation: -0.0476

### Nasdaq Composite

- Overlap window: 2016-12-12 to 2026-12-08
- Overlap observations: 2462
- Level correlation: 0.1566
- Same-day return correlation: 0.0250
- Next-day return correlation: -0.0459

### Dow Jones Industrial Average

- Overlap window: 2016-12-12 to 2026-12-08
- Overlap observations: 2462
- Level correlation: 0.1881
- Same-day return correlation: 0.0032
- Next-day return correlation: -0.0409

### VIX

- Overlap window: 2016-12-12 to 2026-12-08
- Overlap observations: 2462
- Level correlation: -0.0750
- Same-day return correlation: 0.0329
- Next-day return correlation: -0.0114

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
