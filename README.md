# Trader-Performance-vs-Market-Sentiment

# 📊 Trader Performance vs Market Sentiment Analysis

## 📌 Project Overview

This project analyzes the relationship between **Bitcoin Market Sentiment (Fear & Greed Index)** and **Hyperliquid trader performance**.

Using historical trading data and daily market sentiment, the analysis explores whether trader profitability and behavior change under different market conditions. The project applies data cleaning, exploratory data analysis (EDA), trader segmentation, and visualization to uncover actionable insights.

---

## 🎯 Objectives

- Analyze trader performance across different market sentiment conditions.
- Compare profitability during Fear, Greed, Neutral, Extreme Fear, and Extreme Greed periods.
- Study changes in trading behavior based on market sentiment.
- Segment traders according to trading activity and profitability.
- Provide actionable insights supported by data visualizations.

---

## 🛠️ Tech Stack

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Google Colab / Jupyter Notebook**

---

## 📂 Dataset

### 1. Bitcoin Fear & Greed Index
Contains the daily market sentiment classification:
- Extreme Fear
- Fear
- Neutral
- Greed
- Extreme Greed

### 2. Hyperliquid Historical Trader Data

Contains:
- Account
- Coin
- Execution Price
- Trade Size
- Trade Direction
- Closed PnL
- Fees
- Timestamp
- Position Information

---

# 🔍 Analysis Performed

### ✔ Data Preparation

- Data Loading
- Missing Value Analysis
- Duplicate Detection
- Timestamp Conversion
- Feature Engineering
- Dataset Merging

### ✔ Performance Analysis

- Total PnL
- Average PnL
- Median PnL
- Win Rate
- Worst Losing Trade (Drawdown Proxy)

### ✔ Trader Behaviour Analysis

- Trade Frequency
- Long vs Short Bias
- Position Size
- Trading Fees

### ✔ Trader Segmentation

- Frequent vs Infrequent Traders
- High Profit vs Low Profit Traders
- Consistent vs Inconsistent Traders

---

# 📈 Visualizations

## Equity Curve

![Equity Curve](Images/chart1.png)

---

## Top 10 Most Profitable Assets

![Top Assets](Images/Chart2.png)

---

## Average Profit by Market Sentiment

![Average PnL](Images/Chart3.png)

---

## Performance Summary

![Performance Summary](Images/Chart4.png)

---

## Business Insights

![Insights](Images/Insight.png)

---

# 💡 Key Findings

- Trader profitability varies across different market sentiment conditions.
- Extreme Greed periods generated the highest average profit per trade.
- Trading activity changed significantly with market sentiment.
- Position size and trader behaviour varied across sentiment categories.
- Frequent traders demonstrated different profitability patterns compared with infrequent traders.

---

# 🚀 Strategy Recommendations

- Adjust position sizing based on prevailing market sentiment.
- Use stricter risk management during high-volatility sentiment periods.
- Monitor trader win rate alongside market sentiment before increasing exposure.
- Segment traders to identify consistent performers and optimize trading strategies.

---

# 📁 Repository Structure

```text
Trader-Performance-vs-Market-Sentiment/
│
├── Images/
│   ├── chart1.png
│   ├── Chart2.png
│   ├── Chart3.png
│   ├── Chart4.png
│   └── Insight.png
│
├── AnalyzingDatafinal.ipynb
├── README.md
└── requirements.txt
```

---

# ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/Nishant18Shr/Trader-Performance-vs-Market-Sentiment.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebook

```text
AnalyzingDatafinal.ipynb
```

4. Run all cells.

---

# 📌 Results

The analysis demonstrates that trader performance and trading behavior are influenced by market sentiment. By combining the Bitcoin Fear & Greed Index with historical trading data, the project highlights behavioral trends, profitability differences, and practical strategies that can support more informed trading decisions.

---

## 👨‍💻 Author

**Nishant Shrivastava**

Aspiring Data Analyst

**Skills**

- Python
- SQL
- Excel
- Power BI
- Data Visualization
- Pandas
- NumPy
