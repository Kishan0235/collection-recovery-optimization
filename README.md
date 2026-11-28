# Collection Recovery Optimization

**Data-driven channel assignment and prioritisation for 10,000 delinquent accounts**

![Status](https://img.shields.io/badge/status-completed-success) ![Domain](https://img.shields.io/badge/domain-Collections%20%7C%20BFSI-blue) ![Type](https://img.shields.io/badge/type-Independent%20Project-orange)

### 📊 [Open the interactive dashboard →](https://kishan0235.github.io/collection-recovery-optimization/)
Filter by channel, DPD bucket, payment history, priority tier, income band and location. The KPIs, charts and channel-routing matrix update instantly.

## 🎯 Objective
Raise the recovery rate from **13.33% to 18.8%** across 10,000 delinquent accounts without adding agents.

## ❗ Key Problem
**69.3% of accounts were in the wrong recovery channel** (Call / Field / Legal), so effort went to the wrong places.

## 🔍 Exploratory Data Analysis
Variables analysed: Days Past Due (DPD), payment history, last contact outcome, number of contact attempts and income band.

**Key insights**
- **Payment history** is the strongest predictor of recovery: Good 19.0% vs Poor 7.5%, an **11.55-point** gap
- **Early-stage accounts (0–30 DPD)** have the highest recovery rate (18.4%)
- The **Legal channel underperforms** (10.3%) because accounts are misallocated to it
- **Income band** has minimal impact on recovery (12.7%–13.6%)

## 🛠️ Solution
1. **Rule-based channel assignment model** that routes each account to Call, Field or Legal based on its risk profile
2. **Priority scoring model (0–100)** built from DPD, payment history, last contact outcome and contact attempts
3. **Segmentation into P1–P4 tiers.** P1 accounts reached a **~24.99% recovery rate**

## 📈 Business Impact
| Metric | Result |
|---|---|
| Total outstanding | ₹86.6 Cr |
| Projected total recovery | **₹11.5 Cr** |
| Uplift if the 18.8% target is met | **~₹4.7 Cr** (+5.5 pts on ₹86.6 Cr) |
| Agent productivity | **+35%** (estimate) |

## 📂 Repository Contents
| File | Description |
|---|---|
| [`index.html`](index.html) | Interactive dashboard (also live on GitHub Pages) |
| `Collection_Recovery_Dataset_Cleaned.xlsx` | Cleaned dataset (10,000 accounts, 24 columns) with a formula-driven Summary sheet and a Cleaning Log |

**Data cleaning done:** removed 2 junk rows, filled 928 blank `last_contact_channel` values with "No Contact", fixed column-name typos (`attempt_score`, `Priority_tier`), and validated 10,000 unique accounts with no out-of-range values.

## 🧠 Skills Used
Exploratory Data Analysis · Segmentation · Predictive Analysis · Rule-based Modeling · Business Impact Modeling · Excel · Data Visualization

## 💡 Takeaway
In collections, *who you call first* matters as much as *how hard you chase*. Analytics and prioritisation turn collections into a predictive, high-impact function.

---
👤 **Kishan Kumar** · [LinkedIn](https://www.linkedin.com/in/kishan-kmr/)
