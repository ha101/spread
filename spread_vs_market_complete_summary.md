# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-16 to 2026-12-08
- Spread observations: 2458

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-16 to 2026-12-08
- Overlap observations: 2458
- Level correlation: 0.1756
- Same-day return correlation: 0.0192
- Next-day return correlation: -0.0480

### Nasdaq Composite

- Overlap window: 2016-12-16 to 2026-12-08
- Overlap observations: 2458
- Level correlation: 0.1548
- Same-day return correlation: 0.0254
- Next-day return correlation: -0.0462

### Dow Jones Industrial Average

- Overlap window: 2016-12-16 to 2026-12-08
- Overlap observations: 2458
- Level correlation: 0.1861
- Same-day return correlation: 0.0036
- Next-day return correlation: -0.0412

### VIX

- Overlap window: 2016-12-16 to 2026-12-08
- Overlap observations: 2458
- Level correlation: -0.0764
- Same-day return correlation: 0.0328
- Next-day return correlation: -0.0112

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
