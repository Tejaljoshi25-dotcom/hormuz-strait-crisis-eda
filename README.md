# hormuz-strait-crisis-eda


# Geopolitical Shockwaves: Analyzing the Global Impact of the Hormuz Strait Crisis

An end-to-end **Exploratory Data Analysis (EDA)** and **Multivariate Analysis** examining how escalating tensions in the Strait of Hormuz (2024–April 2026) impact global energy security, maritime shipping rates, and financial market stability.

---

## Project Overview

The Strait of Hormuz facilitates the daily transit of **20–21 million barrels of oil** and **30% of global LNG**. This project moves beyond headlines to quantify the measurable relationship between geopolitical risk and market reactions across three core pillars:
1. **Geopolitical Risk (GPR Index):** Tracking global tensions and conflict escalation.
2. **Energy & Shipping Costs:** Analyzing Brent Crude Oil prices, LNG indices, and the Baltic Dirty Tanker Index (BDTI).
3. **Financial Stability:** Evaluating market panic via the VIX ("Fear Index") and safe-haven shifts into Gold.

---

## Theoretical Framework

This analysis is anchored in **Nicholas Spykman’s Rimland Theory**, which posits that control over Eurasia's coastal margins—the *Rimland*—determines global power dynamics, contrasting with Halford Mackinder’s land-centric *Heartland Theory*. Modern disruptions along vital maritime corridors like the Strait of Hormuz directly reflect these enduring geopolitical vulnerabilities.

**Key Literature & References:**
- Krane & Alexander (2026); Guo et al. (2025)
- [Britannica – Nicholas John Spykman](https://www.britannica.com/biography/Nicholas-John-Spykman)
- [Britannica – Heartland Theory](https://www.britannica.com/topic/heartland-theory)
- [Encyclopedia – Rimland Concept](https://www.encyclopedia.com/social-sciences/applied-and-social-sciences-magazines/rimland-concept)

---

## Dataset Summary

- **File:** `hormuz_dataset_2024_2026_april.csv`
- **Dimensions:** 851 rows × 16 columns
- **Data Quality:** Zero missing (null) values
- **Timeframe:** January 2024 – April 2026

| Column | Description |
| :--- | :--- |
| `Date` | Observation date |
| `India_Dep_per`, `China_Dep_per`, `Japan_Dep_per`, `USA_Dep_per` | Regional import dependency (%) on Strait of Hormuz transit |
| `Gas_ImpVol_MBD` | Gas/oil import volume (Million Barrels per Day) |
| `GPR_Index` | Geopolitical Risk Index |
| `BDTI_Index` | Baltic Dirty Tanker Index (crude oil shipping freight rates) |
| `VIX_Index` | Volatility Index (market fear gauge) |
| `Brent_Crude_Oil_P` | Brent Crude Oil price |
| `Gold_Price` | Gold price (safe-haven asset) |
| `Inflation_Rate_Percent` | Inflation rate (%) |
| `LNG_Price_Index` | Liquefied Natural Gas Price Index |
| `ECON_Sentiment_Score` | Economic sentiment score |
| `Geo_Shipping_cost` | Geopolitical shipping cost index |
| `Hormuz_crises_status` | Crisis regime (`Open`, `Stable`, `Low_Tension`, etc.) |

---

## Key Analytical Highlights

- **Geopolitical Spikes:** `GPR_Index` averages ~305 but peaks at **1,148**, reflecting periods of tension more than 3× normal baselines.
- **Extreme Market Volatility:** `VIX_Index` exhibits a standard deviation (**113.9**) exceeding its mean (**101.7**), swinging from calm lows (15.5) to panic peaks (508).
- **Shipping Bottlenecks:** `BDTI_Index` spikes up to **15,405**, highlighting severe freight cost surges during disruptions.
- **Positive Skew in Oil Prices:** Brent Crude shows a mean of **218** vs. a median of **158**, driven by extreme shock-induced price spikes.
- **Flight to Safety:** Gold surges up to **4,802**, signaling investor rotation into safe-haven assets during heightened crises.

---

## Tech Stack

- **Language:** Python 3
- **Data Handling:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Plotly
- **Environment:** Jupyter Notebook
