# Brent/WTI Spread vs Market Indexes

- Spread window: 1987-05-20 to 2026-12-01
- Spread observations: 8449

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-08 to 2026-12-01
- Overlap observations: 2459
- Level correlation: 0.1706
- Same-day return correlation: 0.0176
- Next-day return correlation: -0.0479

### Nasdaq Composite

- Overlap window: 1987-05-20 to 2026-12-01
- Overlap observations: 8423
- Level correlation: 0.3450
- Same-day return correlation: -0.0231
- Next-day return correlation: -0.0139

### Dow Jones Industrial Average

- Overlap window: 2016-12-09 to 2026-12-01
- Overlap observations: 2458
- Level correlation: 0.1811
- Same-day return correlation: 0.0020
- Next-day return correlation: -0.0404

### VIX

- Overlap window: 1990-01-02 to 2026-12-01
- Overlap observations: 7800
- Level correlation: -0.0836
- Same-day return correlation: 0.0417
- Next-day return correlation: -0.0145

## Notes

- The Brent-WTI spread itself only begins on 1987-05-20, the earliest official FRED overlap for the two spot benchmarks.
- S&P 500 and DJIA daily FRED series available on this endpoint begin in 2016; Nasdaq begins in 1971 and VIX in 1990.
- Blank market cells in the CSV indicate that the benchmark exists in the spread window but the selected market series does not.
