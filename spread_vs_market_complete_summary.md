# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2017-01-03 to 2026-12-29
- Spread observations: 2462

## Correlations By Series

### S&P 500

- Overlap window: 2017-01-03 to 2026-12-29
- Overlap observations: 2462
- Level correlation: 0.1755
- Same-day return correlation: 0.0226
- Next-day return correlation: -0.0445

### Nasdaq Composite

- Overlap window: 2017-01-03 to 2026-12-29
- Overlap observations: 2462
- Level correlation: 0.1547
- Same-day return correlation: 0.0283
- Next-day return correlation: -0.0437

### Dow Jones Industrial Average

- Overlap window: 2017-01-03 to 2026-12-29
- Overlap observations: 2462
- Level correlation: 0.1854
- Same-day return correlation: 0.0070
- Next-day return correlation: -0.0369

### VIX

- Overlap window: 2017-01-03 to 2026-12-29
- Overlap observations: 2462
- Level correlation: -0.0790
- Same-day return correlation: 0.0309
- Next-day return correlation: -0.0143

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
