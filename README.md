# Cross-Asset Correlation Analysis: Nifty 50, USD/INR, Gold, Oil, Dollar Index

**Question:** How do Nifty 50 returns relate to the rupee, gold, crude oil and the US dollar, and does the relationship change over time?

**Method:** About 5 years of Yahoo Finance data to December 2026. Kept only days when all five markets traded. Calculated daily and weekly returns (weekly reduces the effect of different market closing times) and their correlations, then a 26-week rolling correlation of Nifty with USD/INR.

| Weekly correlation with Nifty | |
|---|---|
| USD/INR | -0.35 |
| Dollar Index | -0.29 |
| Oil | -0.20 |
| Gold | 0.09 |

![Rolling correlation](rolling.png)

**Findings:**
- A weaker rupee and a stronger dollar tended to go with a weaker Nifty.
- Gold showed almost no link with Nifty, so it was not a hedge in this period.
- Gold and the dollar index were consistently negatively related (-0.37 weekly).
- The Nifty–USD/INR correlation stayed negative throughout, averaging -0.34, but ranged from -0.04 (Dec 2023) to -0.69 (Dec 2024).
- Daily correlations were weaker than weekly ones, mainly because the markets close at different times.

**Limitations:** Correlation does not show cause. Relationships are moderate, not strong, and cover one period. Data is from Yahoo Finance and may contain errors.
