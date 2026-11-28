# Collection Recovery Optimization

**Data-driven channel assignment and prioritisation for 10,000 delinquent accounts**

![Status](https://img.shields.io/badge/status-completed-success) ![Domain](https://img.shields.io/badge/domain-Collections%20%7C%20BFSI-blue) ![Type](https://img.shields.io/badge/type-Independent%20Project-orange)

## 🎯 Objective
Raise the recovery rate from **13.33% to 18.8%** across 10,000 delinquent accounts without adding agents.

## ❗ Key Problem
**69.3% of accounts were in the wrong recovery channel** (Call / Field / Legal), so effort went to the wrong places.

## 🔍 Exploratory Data Analysis
Variables analysed: Days Past Due (DPD), payment history, last contact outcome, number of contact attempts and income band.

**Key insights**
- **Payment history** is the strongest predictor of recovery (an **11.55%** performance gap)
- **Early-stage accounts (0–30 DPD)** have the highest recovery potential
- The **Legal channel underperforms** because accounts are misallocated to it
- **Income band** has minimal impact on recovery

## 🛠️ Solution
1. **Rule-based channel assignment model** that routes each account to Call, Field or Legal based on its risk profile
2. **Priority scoring model (0–100)** built from the key drivers above
3. **Segmentation into P1–P4 tiers.** P1 accounts reached a **~24.99% recovery rate**

## 📈 Business Impact
| Metric | Result |
|---|---|
| Projected total recovery | **₹11.51 Cr** |
| Immediate uplift | **5.5% (₹47 L gain)** |
| Agent productivity | **+35%** |

## 🧠 Skills Used
Exploratory Data Analysis · Segmentation · Predictive Analysis · Rule-based Modeling · Business Impact Modeling · Data-driven Decision Making

## 💡 Takeaway
In collections, *who you call first* matters as much as *how hard you chase*. Analytics and prioritisation turn collections into a predictive, high-impact function.

---
👤 **Kishan Kumar** · [LinkedIn](https://www.linkedin.com/in/kishan-kmr/)
