# 📊 Student Performance Analysis

A data science workflow using **Python**, **Pandas**, and **Matplotlib** to analyze student demographics, grades (`G1`, `G2`, `G3`), and behavioral impacts such as study habits and gender performance.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green?style=flat-square)

---

## 💡 Key Analytical Insights

* **Top Performing Gender:** Programmatically determined that **Male** students achieved a higher average final grade (**10.91 / 20**) compared to female students (**9.97 / 20**).
* **Grade Distributions:** Isolated individual distributions for `G1`, `G2`, and `G3` using standalone Matplotlib histograms to track performance shifts and zero-score anomalies.
* **Study Time Impact:** Built scatter plots mapping weekly study categories against grades, utilizing transparency overrides (`alpha`) to accurately spot data density clusters.
* **High Performers:** Calculated that a distinct group of elite students scored strictly above 15/20 in their final marks.

---

## 🛠️ Code Framework Summary

The core operations are built on a modular pipeline designed to be highly optimized and memory-efficient:

### 1. Data Aggregation & Filtering
```python
# Convert types safely and get total high scorers
df['G3'] = pd.to_numeric(df['G3'])
high_scorers = (df['G3'] > 15).sum()

# Dynamic metric calculation for top gender
gender_means = df.groupby("sex")["G3"].mean().sort_values(ascending=False)
