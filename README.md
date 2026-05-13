# 📊 Marketing Campaign Analysis Dashboard

> A Power BI dashboard that diagnoses why marketing spend is not converting to proportional revenue — and identifies which campaigns, channels, and regions are responsible.

---
## 🖼️ Dashboard Preview

![Marketing Campaign Analysis](Marketing_Campaign.png)(Marketing Campaign.png)

## ❓ Problem Statement

Marketing teams often spend budgets without a clear view of **which campaigns are actually driving ROI** vs. which are silently draining resources. Without a unified view of spend, revenue, and performance by campaign type and region, decisions are made on gut feel — leading to budget waste and missed growth opportunities.

**Key pain points this dashboard solves:**
- No visibility into ROI by campaign type (Digital vs Traditional)
- Unclear which regions generate revenue vs. absorb cost
- No way to identify the single best-performing campaign quickly
- Difficulty spotting campaigns with high spend but low returns

---

## 🎯 Goal

To build a **single-page analytical dashboard** that helps marketing managers:
1. Instantly identify the best and worst performing campaigns
2. Compare Total Spend vs. Total Revenue across regions and campaign types
3. Track Average ROI per campaign to prioritize future budget allocation
4. Distinguish Digital vs Traditional campaign performance at a glance

---

## 🃏 KPI Cards — What They Tell You

| KPI Card | Value | Story It Tells |
|---|---|---|
| **Average ROI** | 8.00 | For every ₹1 spent, campaigns return ₹8 on average — but this masks huge variation across campaign types |
| **Total Revenue** | 42.54M | Overall revenue generated across all campaigns and regions |
| **Total Spend** | 25.69M | Total marketing investment — compare with revenue to assess efficiency |
| **Best Campaign** | Influencer Marketing | The single campaign delivering the highest return — signals where to double down |

---

## 📈 Charts — The Story Behind the Numbers

### 1. Total Spend and Total Revenue by Region (Bar Chart)
- **What it shows:** Side-by-side bars for Spend vs. Revenue per region (Africa, Asia, North America, Europe, Oceania, South America)
- **Story:** All regions show Revenue > Spend, but the **gap varies** — some regions like North America have a much larger revenue lift, while South America shows the tightest margins
- **Action:** Reallocate budget from low-gap regions to high-gap ones

### 2. Total Spend and Average ROI by Campaign Name (Combo Chart)
- **What it shows:** Bar = spend per campaign, Line = average ROI — overlaid
- **Story:** High-spend campaigns don't always have the best ROI. For example, some campaigns with moderate spend (Influencer, Social Media) have **ROI above 1.0**, while heavy spenders like Billboards show ROI near 0.45
- **Action:** Identify and cut campaigns where spend is high but ROI line dips below average

### 3. Total Spend and Revenue by Region (Horizontal Bar)
- **What it shows:** Cleaner horizontal view of the same regional data — easier to compare values
- **Story:** Reinforces which regions are efficient (revenue significantly exceeds spend) and which are borderline
- **Action:** Set region-specific KPI targets based on gap size

### 4. Count of Campaign by Type — Digital vs Traditional (Donut)
- **What it shows:** 3 Digital vs 5 Traditional (62.5% Traditional)
- **Story:** The company leans heavily Traditional, yet Influencer Marketing (Digital) is the best campaign — suggesting **underinvestment in high-ROI Digital channels**
- **Action:** Shift budget mix toward Digital; test scaling top Digital campaigns

### 5. Count of Average ROI (Gauge Chart)
- **What it shows:** Overall average ROI visualized as a gauge (score: 8)
- **Story:** ROI of 8 looks strong in isolation, but combined with campaign-level data, it reveals that **a few campaigns are inflating the average**
- **Action:** Investigate outliers pulling the average up — are they repeatable or one-time?

---

## 🔧 Root Cause Analysis — Why Is the Problem Happening?

| Symptom | Root Cause | Fix |
|---|---|---|
| Low ROI in some campaigns | High spend on Traditional (Billboards, TV, Radio) with poor conversion | Reduce Traditional budget; A/B test with Digital equivalents |
| Revenue-Spend gap is small in certain regions | Campaigns not localized — same creative/channel mix used globally | Customize campaign strategy by region |
| One campaign (Influencer) outperforms all | Influencer pipeline is not scaled — treated as a single campaign | Build a structured Influencer program; test across more niches |
| Average ROI of 8 hides underperformers | No campaign-level kill switch — poor ROI campaigns keep running | Set a minimum ROI threshold (e.g., 5.0); auto-flag campaigns below it |
| Digital underrepresented at 37.5% | Historical bias toward Traditional channels | Allocate 20% of next quarter's budget to Digital-only campaigns and measure delta |

---

## 🗂️ Files in This Repository

```
Marketing Campaign Analysis Dashboard/
├── Marketing Campaign Analysis.pbix       # Power BI dashboard file
├── marketing campaign details.csv         # Campaign metadata (names, types, spend)
├── marketing campaign performance.csv     # Performance metrics (revenue, ROI)
├── region performance.csv                 # Regional breakdown data
└── Marketing Campaign.png                 # Dashboard preview screenshot
```

---

## 🛠️ Tools Used

- **Power BI Desktop** — Dashboard & visualizations
- **Power Query** — Data cleaning and transformation
- **DAX** — KPI calculations (Average ROI, Total Revenue, Total Spend)
- **CSV files** — Source data

---

## 🚀 How to Use

1. Clone or download this repository
2. Open `Marketing Campaign Analysis.pbix` in Power BI Desktop
3. If prompted, re-link the CSV files from their local paths
4. Use the **campaign type filter** (Digital/Traditional) to drill down
5. Hover over chart bars to see exact values per campaign/region

---

## 👤 Author

Made by **Shraddha Maheshwari**
