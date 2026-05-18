# 🧪 A/B Test Results Analysis – Descriptive Approach

> Analyze website A/B test results by computing conversion rates, validating data quality and forming a data-driven launch recommendation.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Level](https://img.shields.io/badge/Level-Intermediate-orange)

---

## 📊 Dataset
| Property | Detail |
|----------|--------|
| **File** | `ab_data.csv` |
| **Records** | 294,478 rows |
| **Columns** | user_id, timestamp, group, landing_page, converted |

> 📥 **Download:** [A/B Test Data — Kaggle](https://www.kaggle.com/datasets/zhangluyuan/ab-testing)

## 📁 Structure
```
├── 📓 AB_Test_Analysis.ipynb
├── 📝 note.md · 📄 README.md
├── 🖼️ chart1_conversion_comparison.png       # Control vs Treatment
├── 🖼️ chart2_daily_conversion_trend.png      # Temporal bias check
├── 🖼️ chart3_conversion_funnel.png           # Funnel visualization
└── 🖼️ chart4_hourly_conversion.png           # ⭐ By hour of day
```

## 🔍 Key Results
| Metric | Value |
|--------|-------|
| 🔵 Control | 12.04% |
| 🔴 Treatment | 11.88% |
| 📉 Difference | -0.16pp |
| 🚫 Recommendation | **DO NOT LAUNCH** |

## ✅ Deliverables
- [x] Misassignment detection & removal
- [x] Conversion rate comparison (absolute + relative)
- [x] Temporal bias check
- [x] Summary table
- [x] Business recommendation with justification
- [x] ⭐ Hourly conversion segmentation
- [x] ⭐ Impact per 1M users projection

---
<p align="center"><i>Built with 🐍 Python | 📊 pandas | 🎨 matplotlib + seaborn</i></p>
