# 📊 Marketing Performance Dashboard | Facebook Ads — Google Sheets

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/64785a9a-5fc7-404a-a573-94f00db98ffb" />


**Author:** Lê Anh Tuấn

**Tool Used:** Google Sheets

---

[![View Dashboard](https://img.shields.io/badge/Google%20Sheets-View%20Dashboard-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](https://docs.google.com/spreadsheets/d/1GrAzl7X06vj9XfqGydGCIcvBj4CJ520PsL0u_-1q3jU/edit?gid=828290764#gid=828290764)

<img src="https://github.com/LeAnhTuan289/Marketing-Performance-Dashboard/blob/8a2d5b1bcf48804b63ddcdbe3c68b7f5af56ef4e/Screenshot%202026-08-11%20203936.png?raw=true" width="1200">

---

## 📑 Table of Contents
1. [📌 Background & Overview](#-background--overview)
2. [📂 Dataset Description & Data Structure](#-dataset-description--data-structure)
3. [🧠 Design Thinking Process](#-design-thinking-process)
4. [📊 Key Insights & Visualizations](#-key-insights--visualizations)
5. [🔎 Final Conclusion & Recommendation](#-final-conclusion--recommendation)

---

## 📌 Background & Overview

### 🎯 Project Objectives

**📖 What is this project about?**

This project builds an **interactive Marketing Performance Dashboard** in Google Sheets to track and evaluate the effectiveness of **Facebook Ads campaigns** for a business operating in the Vietnamese market.

The dashboard provides a centralized view of campaign spending, messaging efficiency, and performance rankings — helping the marketing team quickly identify which campaigns are delivering the best ROI and which are draining budget inefficiently.

### ❓ Business Questions

✔️ How is the total marketing budget being spent across Facebook Ads campaigns?

✔️ What is the cost efficiency per message (CPMess) across campaigns?

✔️ Which campaigns are the **top spenders** and are they generating proportional engagement?

✔️ Which campaigns are **most efficient** (lowest Cost per Message) vs. **most inefficient** (highest Cost per Message)?

✔️ How does actual Cost per Message compare to the Target CPMess benchmark?

### 👤 Target Audience

- **Marketing Team**: to monitor daily/weekly campaign performance and decide which campaigns to scale, pause, or optimize.
- **Marketing Manager / Head of Growth**: to review overall Facebook Ads spend efficiency and allocate budget based on campaign ROI.

### 🎯 Project Outcome

- Developed a **self-service Google Sheets dashboard** that tracks Facebook Ads campaign performance from **26/06/2026 to 11/08/2026** across all locations.

- Key headline metrics:
  - 💰 **Total Spent**: 58,370,666 VND
  - 💬 **Total Messages**: 2,482
  - 📩 **Cost per Message**: 23,518 VND (vs. Target: 21,000 VND → **+12% above target**)
  - 📣 **Campaign Messages**: 2,008
  - 🤝 **Campaign Engagement**: 473

- The dashboard clearly surfaces the **Top 5 Most Efficient** and **Top 5 Most Inefficient** campaigns by Cost per Message, along with **Top 5 Highest Spend** campaigns — enabling fast, data-driven budget decisions.

---

## 📂 Dataset Description & Data Structure

### 📌 Data Source

- **Source**: Facebook Ads Manager data, consolidated manually into Google Sheets
- **Period**: 26/06/2026 – 11/08/2026
- **Location**: ALL (aggregated across all target areas)
- **Format**: Google Sheets (.gsheet)

### 📊 Data Structure

The dashboard is built on campaign-level performance data with the following key fields:

| Field | Description |
|-------|-------------|
| `Campaign Name` | Name of the Facebook Ads campaign (e.g., `07_HEAD_Hoa cat canh`) |
| `Amount Spent` | Total budget spent on the campaign (VND) |
| `Cost Per Message (CPMess)` | Budget spent divided by number of messages received |
| `Compare to AVG` | % difference vs. the average Cost per Message across all campaigns |
| `Campaign Messages` | Number of messages generated directly from campaign ads |
| `Campaign Engagement` | Total engagement actions (reactions, comments, shares) from campaigns |

### 📊 Dashboard Sections

The Google Sheets dashboard is structured into **3 main sections**:

#### 1️⃣ KPI Summary Header
Displays top-line metrics for the entire selected period:

| Metric | Value |
|--------|-------|
| Total Spent | 58,370,666 VND |
| Total Messages | 2,482 |
| Cost per Message | 23,518 VND |
| Target CPMess | 21,000 VND |
| Campaign Messages | 2,008 |
| Campaign Engagement | 473 |

#### 2️⃣ Top 5 Most Inefficient Campaigns (Highest Cost per Message)

| Campaign Name | Cost per Mess | Amount Spent | vs. AVG |
|---------------|---------------|--------------|---------|
| BR_HTM_Tuong tac | 96,107 VND | 1,922,147 VND | +408.65% |
| 07_Q7_Hoa cat canh | 73,073 VND | 2,557,571 VND | +310.71% |
| 07_Q2_Hoa cat canh | 69,326 VND | 2,842,379 VND | +294.78% |
| 13_Campaigns Trung thu 2022 | 66,523 VND | 1,530,031 VND | +282.86% |
| 13_HEAD_Campaign_08.03 | 64,395 VND | 1,738,660 VND | +273.81% |

#### 3️⃣ Top 5 Highest Spend Campaigns

| Campaign Name | Amount Spent | Cost per Mess | vs. AVG |
|---------------|--------------|---------------|---------|
| 07_HEAD_Hoa cat canh | 11,044,200 VND | 33,467 VND | +142.30% |
| 10_HEAD_Lan Ho diep | 8,666,698 VND | 19,389 VND | +82.44% |
| 11_Q7_Hon hop | 7,140,841 VND | 13,654 VND | +58.06% |
| 05_HEAD_Thiet ke | 5,604,904 VND | 23,750 VND | +100.98% |
| 11_Q2_Hon hop | 4,754,467 VND | 17,352 VND | +73.78% |

#### 4️⃣ Top 5 Most Efficient Campaigns (Lowest Cost per Message)

| Campaign Name | Cost per Mess | Amount Spent |
|---------------|---------------|--------------|
| 11_Q7_Hon hop | 13,654 VND | 7,140,841 VND |
| 01_HEAD_Embrace of Tana | 16,265 VND | 4,082,502 VND |
| 11_Q2_Hon hop | 17,352 VND | 4,754,467 VND |
| 04_HEAD_Breezy | 18,841 VND | 3,485,614 VND |
| 10_HEAD_Lan Ho diep | 19,389 VND | 8,666,698 VND |

---

## 🧠 Design Thinking Process

### 1️⃣ Empathize — Understand the Stakeholder

| Question | Answer |
|----------|--------|
| **Who** uses this dashboard? | Marketing team, Marketing Manager |
| **What** do they need to know? | Is our Facebook Ads budget being spent efficiently? Which campaigns to scale or cut? |
| **When** do they use it? | Weekly/monthly campaign review meetings |
| **Where** do they view it? | Google Sheets (shared link) |
| **Why** does this matter? | To prevent budget waste and maximize message volume within cost targets |
| **How** is success measured? | Cost per Message ≤ Target CPMess (21,000 VND) |

### 2️⃣ Define — Key Metrics to Track

The core metric chosen is **Cost per Message (CPMess)** because:
- It directly measures campaign efficiency for a message-driven marketing goal
- It is comparable to the pre-set **Target CPMess benchmark (21,000 VND)**
- It enables fair comparison across campaigns of different sizes and budgets

### 3️⃣ Design — Dashboard Layout

The dashboard follows a **top-down decision flow**:
1. **Header KPIs** → Get the big picture instantly
2. **Inefficient Campaigns** → Identify waste quickly
3. **High Spend Campaigns** → Validate if big budgets are justified
4. **Efficient Campaigns** → Find models to replicate

---

## 📊 Key Insights & Visualizations

### 💡 Insight 1: Overall Cost Efficiency is Below Target

- Actual **Cost per Message = 23,518 VND** vs. Target **21,000 VND**
- The portfolio is running **12% above the efficiency target**, indicating room for optimization

### 💡 Insight 2: Worst Performing Campaigns Inflate Costs Massively

- `BR_HTM_Tuong tac` costs **96,107 VND/message** — over **4× the portfolio average**
- The top 5 inefficient campaigns all exceed the average by **+270% to +408%**
- These campaigns represent **significant budget leakage** that should be paused or restructured

### 💡 Insight 3: Best ROI Campaigns Are Also Among the Highest Spenders

- `11_Q7_Hon hop` and `11_Q2_Hon hop` appear in **both** the "Top 5 Most Efficient" AND "Top 5 Highest Spend" lists
- This signals these campaigns have strong **scalability potential** — more budget can likely generate proportionally more messages at low cost

### 💡 Insight 4: `07_HEAD_Hoa cat canh` Is the Biggest Spend but Not the Best Value

- With **11,044,200 VND** spent (highest in portfolio), it only achieves **33,467 VND/message** — **+142% above average**
- Budget reallocation from this campaign to the more efficient `11_Q7_Hon hop` could significantly improve overall CPMess

---

## 🔎 Final Conclusion & Recommendation

| Priority | Campaign Action | Recommendation |
|----------|----------------|----------------|
| 🔴 **Pause/Cut** | BR_HTM_Tuong tac, 07_Q7_Hoa cat canh, 07_Q2_Hoa cat canh | CPMess is 3–4× the average. No justification for continued spend at current rates. |
| 🟡 **Optimize** | 07_HEAD_Hoa cat canh, 05_HEAD_Thiet ke | High spend but above-average cost. Review targeting, creative, and audience. |
| 🟢 **Scale** | 11_Q7_Hon hop, 11_Q2_Hon hop, 10_HEAD_Lan Ho diep | Below-average CPMess with significant spend already. Strong candidates for increased budget. |
| 🔵 **Monitor** | 01_HEAD_Embrace of Tana, 04_HEAD_Breezy | Efficient but lower spend. Test with higher budgets to validate scalability. |

> **Overall Target**: Reduce blended Cost per Message from **23,518 VND → ≤21,000 VND** by reallocating budget away from inefficient campaigns and scaling efficient ones.

---

> 📎 **Live Dashboard**: [View on Google Sheets](https://docs.google.com/spreadsheets/d/1GrAzl7X06vj9XfqGydGCIcvBj4CJ520PsL0u_-1q3jU/edit?gid=828290764#gid=828290764)
>
> **Author**: Lê Anh Tuấn | **Tool**: Google Sheets | **Domain**: Digital Marketing Analytics
