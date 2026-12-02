# 🏡 Big Bear or Joshua Tree? Airbnb Investment Dashboard

![Dashboard](dashboard.png)

One of my first Power BI projects: where should you buy a vacation home,
🏔 Big Bear or 🌵 Joshua Tree, and is Airbnb better than long-term rent?

**Data:** [Kaggle](https://www.kaggle.com/datasets/computingvictor/zillow-market-analysis-and-real-estate-sales-data): 7,397 Airbnb listings (2019–2022) + 350 Zillow homes for sale

**Tools:** Power BI · Power Query · DAX

## 🧹 What I Had to Fix
- Fixed mixed decimal formats (commas vs dots) that silently broke numbers
- Unified listing IDs across files (avoided a 34% double count)
- Turned duplicate "pool" files into a `HasPool` column; removed 3 hidden duplicates

## 📊 What the Data Says
- **Joshua Tree wins:** homes ~37% cheaper, Airbnb yield **14.9% vs 7.8%**
- **Airbnb beats long-term rent:** 9.9% vs 5.5% a year
- **Opposite seasons:** desert peaks in spring, mountains in winter
- **The boom is cooling:** yield fell from 12.3% (2021) to 9.6% (2022) as listings grew 68%

*Yields are gross (before costs).*

## 🧩 Data Model
![Data Model](model.png)

---
👤 **Ali Shamseddini** · [LinkedIn](https://www.linkedin.com/in/ali-shamseddini-b4b989328)
