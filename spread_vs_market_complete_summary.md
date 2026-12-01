# Brent/WTI Spread vs Market Indexes (Complete Case)

- Spread window: 2016-12-01 to 2026-11-24
- Spread observations: 2460

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-01 to 2026-11-24
- Overlap observations: 2460
- Level correlation: 0.1662
- Same-day return correlation: 0.0174
- Next-day return correlation: -0.0495

### Nasdaq Composite

- Overlap window: 2016-12-01 to 2026-11-24
- Overlap observations: 2460
- Level correlation: 0.1461
- Same-day return correlation: 0.0235
- Next-day return correlation: -0.0488

### Dow Jones Industrial Average

- Overlap window: 2016-12-01 to 2026-11-24
- Overlap observations: 2460
- Level correlation: 0.1779
- Same-day return correlation: 0.0012
- Next-day return correlation: -0.0414

### VIX

- Overlap window: 2016-12-01 to 2026-11-24
- Overlap observations: 2460
- Level correlation: -0.0769
- Same-day return correlation: 0.0350
- Next-day return correlation: -0.0097

## Notes

- This file keeps only rows where S&P 500, Nasdaq, DJIA, and VIX all have closes on the same date.
- Spread, market changes, and market returns are recomputed against the previous retained complete-case row so the panel stays aligned.
- In practice, this yields the shared four-index window beginning on 2016-03-21 and excludes dates like 2018-12-05 and the spread-only tail on 2026-03-23.
