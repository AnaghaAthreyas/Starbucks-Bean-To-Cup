# Starbucks North America: COGS and Waste Variance Analysis

A variance analysis of Starbucks' North America product and distribution costs (COGS) for fiscal 2026 vs fiscal 2025, built from the FY2026 10-K and quarterly earnings releases.

![COGS rate by quarter](starbucks_na_cogs_rate.png)

## What it covers
- Revenue vs rate variance bridge for annual and quarterly COGS
- Waste reduction scenarios (assumptions, since Starbucks does not report waste)
- FY2027 revenue growth and COGS rate scenarios

## Key findings
- COGS grew 8.5% against revenue growth of 5.6%, moving the COGS rate from 27.87% to 28.65% (+78 bps)
- About USD 425M of the increase came from higher sales and about USD 226M from the higher rate
- The rate pressure was concentrated in Q1 (+151 bps) and Q2 (+209 bps). Q3 improved by 90 bps, but management said tariff refunds largely offset earlier tariffs, so it is not a trend

## Files
- Starbucks_NA_COGS_Analysis.ipynb: the full notebook
- Starbucks_NA_COGS_Waste_Analysis.xlsx: all tables
- starbucks_na_cogs_rate.png: the chart

## Tools
Python (pandas, matplotlib), Excel

## Notes
- Source: Starbucks FY2026 Form 10-K, FY2026 Forms 10-Q and earnings releases (public filings only)
- Q4 figures are derived (full year minus Q1 to Q3)
- Waste and FY2027 figures are scenario assumptions, not Starbucks data
- Chart note: the y-axis starts at 25%
