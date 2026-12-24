# Brent/WTI Spread vs Market Indexes

- Spread window: 1987-05-20 to 2026-12-22
- Spread observations: 8464

## Correlations By Series

### S&P 500

- Overlap window: 2016-12-28 to 2026-12-22
- Overlap observations: 2462
- Level correlation: 0.1762
- Same-day return correlation: 0.0228
- Next-day return correlation: -0.0438

### Nasdaq Composite

- Overlap window: 1987-05-20 to 2026-12-22
- Overlap observations: 8438
- Level correlation: 0.3482
- Same-day return correlation: -0.0212
- Next-day return correlation: -0.0125

### Dow Jones Industrial Average

- Overlap window: 2016-12-28 to 2026-12-22
- Overlap observations: 2462
- Level correlation: 0.1863
- Same-day return correlation: 0.0071
- Next-day return correlation: -0.0364

### VIX

- Overlap window: 1990-01-02 to 2026-12-22
- Overlap observations: 7815
- Level correlation: -0.0831
- Same-day return correlation: 0.0393
- Next-day return correlation: -0.0162

## Notes

- The Brent-WTI spread itself only begins on 1987-05-20, the earliest official FRED overlap for the two spot benchmarks.
- S&P 500 and DJIA daily FRED series available on this endpoint begin in 2016; Nasdaq begins in 1971 and VIX in 1990.
- Blank market cells in the CSV indicate that the benchmark exists in the spread window but the selected market series does not.
