# Historical FIFA World Cup Performance & Expansion Analysis

An end-to-end Exploratory Data Analysis (EDA) engine built using **Python**, **Pandas**, **NumPy**, and **Seaborn** to evaluate how structural tournament scale modifications and host nation dynamics influence global scoring metrics across World Cup history (1930–2022).

## 📌 Project Overview
This project shifts away from generic football statistics to evaluate the World Cup through an operational framework. It addresses two primary analytical dimensions:
1. **Structural Scale Shifts:** Evaluating whether expanding the tournament team pool (from historical sizes to 24 teams, and eventually 32 teams) dilutes or enhances global tournament production metrics.
2. **Host Match Context Vectors:** Engineering a custom categorical column to parse true host-country matches away from neutral-venue baselines to isolate the statistical impact of home-field advantage.

## 🛠️ Tech Stack & Skills Demonstrated
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Data Paradigms:** Structural Cohort Analysis, Time-Series Vector Partitioning, Custom Feature Engineering, Conditional Data Aggregation.

---

## 📈 Key Analytical Insights

### 1. Tournament Format Cohort Analysis
By segmenting World Cup history into its structural formatting eras, the analysis tracks how scaling the tournament impacts overall goal volumes:

| Tournament Format Era | Historical Range | Average Total Goals Per Edition |
| :--- | :--- | :--- |
| **Legacy Format (< 24 Teams)** | 1930 – 1978 | **95 goals** |
| **Expanded Format (24 Teams)** | 1982 – 1994 | **133 goals** |
| **Modern Format (32 Teams)** | 1998 – 2022 | **162 goals** |

*Insight:* Historical format expansions have systematically raised the entertainment floor of the tournament without diluting baseline scoring productivity.

### 2. The Host Match Context Lift
By bypassing administrative "Home vs Away" labeling and isolating matches where the actual tournament host country was on the pitch, a clear performance premium emerged:

* **Neutral Venue Matches:** 2.81 average total goals per match.
* **Host Country Matches:** **2.89 average total goals per match.**

---

## 💻 Code Architecture & Methodology

The core data pipeline executes logical steps to clean and transform raw match tables into highly isolated metric series:

```python
# Segmenting the historical scale cohorts
goals_before_1982 = df[df['Year'] < 1982].groupby('Year')['total_goals'].sum()
goals_with_24teams = df[(df['Year'] >= 1982) & (df['Year'] <= 1994)].groupby('Year')['total_goals'].sum()
goals_with_32teams = df[df['Year'] > 1994].groupby('Year')['total_goals'].sum()

# Extracting context-aware averages
print(f"Pre-1982 Average: {goals_before_1982.mean().astype(int)}")
print(f"24-Team Average:  {goals_with_24teams.mean().astype(int)}")
print(f"32-Team Average:  {goals_with_32teams.mean().astype(int)}")