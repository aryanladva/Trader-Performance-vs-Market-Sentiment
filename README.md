# Trader Performance vs Market Sentiment  
### Primetrade.ai – Round 0 Assignment  
Author: Aryan Prajapati  

---

## 📌 Objective

This project analyzes how Bitcoin market sentiment (Fear & Greed Index) impacts trader behavior and performance on Hyperliquid.

The goal is to identify statistically supported behavioral patterns and derive actionable trading insights based on sentiment regimes.

---

## 📂 Datasets Used

### 1️⃣ Bitcoin Market Sentiment (Fear & Greed Index)
- Columns: timestamp, value, classification
- Sentiment Categories:
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

### 2️⃣ Historical Trader Data (Hyperliquid)
Includes:
- Account
- Timestamp
- Side (Long/Short)
- Size USD
- Closed PnL
- Trade identifiers

---

## 🧹 Data Preparation

- Checked dataset shapes
- Handled missing values
- Checked duplicate records
- Converted timestamps to datetime
- Aligned both datasets at daily level
- Merged sentiment with trader daily performance

Key engineered features:
- Daily PnL per trader
- Win rate
- Number of trades per day
- Sentiment encoding
- Exposure segmentation
- Frequency segmentation

---

## 📊 Analysis Performed

### 1️⃣ Performance by Sentiment
- Average PnL comparison
- PnL volatility (standard deviation)
- Distribution visualization

### 2️⃣ Behavioral Analysis
- Trade frequency changes across sentiment regimes
- Win rate comparison
- Long vs Short bias analysis

### 3️⃣ Trader Segmentation
- High vs Low exposure traders
- Frequent vs Infrequent traders

### 4️⃣ Bonus: Predictive Modeling
- Target: Daily trader profitability
- Used StratifiedGroupKFold (grouped by account)
- Prevented data leakage
- Addressed class imbalance
- Achieved realistic ~70% accuracy

---

## 🔍 Key Insights

1. Profitability varies significantly across sentiment regimes, with extreme sentiment phases showing higher volatility.
2. Trade frequency increases during Greed periods, indicating elevated speculative activity.
3. Extreme Fear periods show wider dispersion in PnL outcomes, reflecting higher risk.
4. High exposure traders experience amplified gains and losses.
5. Frequent traders demonstrate more consistent performance compared to infrequent traders.

---

## 🚀 Strategy Recommendations

1. Reduce exposure during Extreme Fear periods to manage volatility risk.
2. Increase trade frequency selectively during Greed periods for historically consistent traders.
3. Avoid aggressive directional bias during extreme sentiment conditions.
4. Implement sentiment-aware risk scaling in automated strategies.

---

## 🛠 How to Run

1. Place both CSV files in the same directory:
   - `fear_greed_index.csv`
   - `historical_data.csv`

2. Open: