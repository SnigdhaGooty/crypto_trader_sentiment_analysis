# 📊 Crypto Trader Sentiment Analysis

## 📌 Objective
Analyze how market sentiment (Fear/Greed) affects trader performance and behavior.

---

## 📂 Datasets
- Historical Trader Data
- Bitcoin Fear & Greed Index

---

## ⚙️ Methodology
- Data Cleaning & Preprocessing
- Merging datasets using date
- Statistical analysis
- Visualization

---

## 📊 Key Insights
The analysis reveals a strong relationship between market sentiment and trader behavior:

- Traders achieve the highest average profits during Extreme Greed indicating strong performance in bullish conditions.
- However, the highest total profits occur during Fear, due to increased
trading activity.
- The win rate is highest in Extreme Greed, suggesting more consistent success in upward-trending markets.
- Traders exhibit higher risk-taking behavior during Fear, with the largest average trade sizes observed in such conditions.
- Trading volume is also highest during Fear, indicating increased market participation during uncertain periods.
- A higher number of sell trades across all sentiments suggests
profit-booking in Greed and panic selling in Fear.

---

## Conclusion
Market sentiment significantly influences trading performance and behavior.

- Bullish markets (Greed) lead to higher profitability and success rates.
- Fear-driven markets result in increased trading activity and risk-taking.
- Emotional factors such as fear and greed strongly impact decision-making, leading to patterns like overtrading and panic selling.

Understanding these patterns can help traders:

- Avoid emotional decisions
- Optimize entry and exit strategies
- Manage risk more effectively

---

## Strategic Recommendations
- Focus on structured strategies during Fear markets to leverage high activity
- Avoid overconfidence in Extreme Greed conditions
- Implement risk management techniques to control large trade sizes
- Use sentiment indicators as a decision-support tool

---

## 🚀 How to Run
```bash
pip install -r requirements.txt
python analysis.py


