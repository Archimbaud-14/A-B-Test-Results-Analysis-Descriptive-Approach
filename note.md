# 📝 Note: A/B Test Results Analysis – Descriptive Approach

## Methodology

### 1. Data Loading
- Loaded `ab_data.csv`: **294,478 rows**, 5 columns
- Columns: user_id, timestamp, group, landing_page, converted
- ~147K control, ~147K treatment (balanced)

### 2. Data Validation
- **3,894 misassigned rows** detected and removed:
  - treatment + old_page: ~1,947
  - control + new_page: ~1,947
- Duplicate users removed (keep first)
- Clean dataset: ~290K unique users

### 3. Conversion Rate Comparison

| Group | Users | Conversions | Rate |
|-------|-------|-------------|------|
| Control (old_page) | ~145K | ~17,489 | **12.04%** |
| Treatment (new_page) | ~145K | ~17,264 | **11.88%** |
| **Difference** | - | - | **-0.16pp** |

- Absolute difference: **-0.16 percentage points**
- Relative difference: **-1.3%**
- Treatment converts **worse** than control

### 4. Temporal Bias Check
- Daily conversion rates are stable for both groups
- No upward/downward trend detected
- Standard deviation < 1pp → no temporal bias

### 5. Visualizations

| # | Chart | File |
|---|-------|------|
| 1 | Bar | Conversion rate comparison | `chart1_conversion_comparison.png` |
| 2 | Line | Daily conversion trend | `chart2_daily_conversion_trend.png` |
| 3 | Bar | Conversion funnel | `chart3_conversion_funnel.png` |
| 4 | Line ⭐ | Hourly conversion | `chart4_hourly_conversion.png` |

---

## 🚫 Business Recommendation: DO NOT LAUNCH

**Evidence:**
1. Treatment converts **0.16pp worse** than control
2. Gap is **consistent** across all days (no temporal bias)
3. No hour-of-day segment favors treatment
4. At 1M users scale → **~1,600 lost conversions**
5. No justification for cost/risk of switching

**Next steps:** UX research on why new page underperforms; test a third variant

## Technical Stack
- **Python 3.13**: pandas, matplotlib, seaborn
- **Dataset**: A/B Test Data (294,478 × 5)

*Analysis completed May 2026*
