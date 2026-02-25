📄 Executive Summary
Trader Performance vs Market Sentiment

Primetrade.ai – Round 0 Assignment
Author: Aryan Prajapati

🎯 Objective

The objective of this analysis was to examine how Bitcoin market sentiment (Fear & Greed Index) influences trader behavior and performance on Hyperliquid. The goal was to identify measurable behavioral shifts and derive actionable trading insights from sentiment regimes.

📊 Methodology

Data Cleaning & Alignment

Validated dataset shapes, missing values, and duplicates.

Converted timestamps and aligned both datasets at daily level.

Merged sentiment data with daily trader-level performance.

Feature Engineering

Daily PnL per trader

Win rate

Trade frequency per day

Exposure segmentation (High vs Low size)

Frequency segmentation (Frequent vs Infrequent traders)

Sentiment encoding for modeling

Performance & Behavioral Analysis

Compared average PnL across sentiment regimes

Measured volatility using standard deviation

Analyzed trade frequency and win-rate variation

Evaluated long vs short positioning bias

Conducted trader segmentation analysis

Bonus Predictive Modeling

Built a Random Forest classifier to predict daily profitability.

Used StratifiedGroupKFold (grouped by account) to prevent data leakage.

Addressed class imbalance.

Achieved realistic performance (~70% accuracy).

🔍 Key Findings

Profitability varies significantly across sentiment regimes, with Extreme Fear and Extreme Greed showing higher volatility in outcomes.

Trade activity increases during Greed phases, suggesting higher speculative participation.

Extreme Fear periods exhibit wider dispersion in PnL, indicating elevated risk exposure.

High exposure traders experience amplified gains and losses, especially during sentiment extremes.

Frequent traders show more stable performance patterns compared to infrequent participants.

🚀 Strategy Recommendations

Reduce exposure and leverage during Extreme Fear periods to control downside risk.

Increase trade participation selectively during Greed phases for historically consistent traders.

Avoid aggressive directional bias during extreme sentiment regimes.

Implement sentiment-aware dynamic risk scaling in trading systems.

✅ Conclusion

The analysis demonstrates that market sentiment has a measurable impact on trader behavior, risk exposure, and performance volatility. Incorporating sentiment-aware adjustments into trading strategies can improve risk management and potentially enhance performance consistency.