# YouTube Shorts Performance Analysis
## Digital Media Analytics — Business Intelligence Case Study

> An end-to-end digital media analytics project analyzing 
> 800 YouTube Shorts across 552 channels to identify content 
> performance drivers and deliver data-driven strategy 
> recommendations for content creators and digital marketers.

**Project Owner:** Vasu Sharma  
**Project Type:** Digital Media Analytics / Business Intelligence Portfolio  
**Status:** ✅ Completed  
**Date:** 2025  
**Tools:** SQL · PostgreSQL · Power BI  
**GitHub:** [View Repository](https://github.com/vasu39419-spec/YouTube-Shorts-Analysis)

---

## 📁 Project Documentation

| Document | Description | Link |
|----------|-------------|------|
| 📄 Business Context | Problem statement, stakeholders, objectives | [View](./Business_Context.md) |
| 🔍 SQL Queries | All analysis queries for content metrics | [View Queries] |
| 📊 Dashboard | 4-page Power BI KPI dashboard | See screenshots below |

---

## 🎯 Business Context

### The Business Problem

Content creators and digital marketing teams struggle to 
understand what drives YouTube Shorts performance without 
structured data analysis.

Key questions stakeholders needed answered:

- Does video age affect daily view performance?
- Which channels generate the highest engagement?
- What content patterns drive stronger performance?
- How do channels compare across key metrics?
- What strategy changes can improve content performance?

### My Approach (Business Analysis Thinking)

I treated this as a **digital media business intelligence problem:**

1. Defined business problem and stakeholder questions
2. Collected data on 800 Shorts across 552 channels
3. Stored in PostgreSQL for structured analysis
4. Wrote SQL queries for performance metrics
5. Built 4-page KPI dashboard in Power BI
6. Delivered actionable content strategy recommendations

### Business Impact

| Metric | Value |
|--------|-------|
| Shorts Analyzed | 800 videos |
| Channels Analyzed | 552 channels |
| Key Finding | 0–90 day videos get 4x higher daily views |
| Business Value | Data-driven content strategy decisions |
| Stakeholder Benefit | Reduced guesswork in content planning |

---

## 👥 Stakeholders Identified

| Stakeholder | Role | Key Question |
|-------------|------|--------------|
| Content Creators | Primary User | What makes Shorts perform better? |
| Digital Marketers | Primary User | How to optimize content strategy? |
| Brand Managers | Secondary User | Which channels to partner with? |
| Strategy Teams | Report Consumer | What are market-wide trends? |

---

## 📈 Key Business Findings

✅ **0–90 day videos generate 4x higher daily views**
than older content — most critical finding

✅ **Fresh content strategy** is more important than
total channel size for daily performance

✅ **552 channels benchmarked** revealing clear
performance distribution patterns

✅ **Top performing channels** identified for
potential brand partnership opportunities

✅ **Content age is the strongest predictor**
of daily view performance

---

## 📊 Dashboard Pages

| Page | Business Question Answered |
|------|---------------------------|
| 📌 Channel Overview | Which channels are performing best overall? |
| 📈 Performance Analysis | What drives higher daily views? |
| 🎓 Content Age Impact | How does video age affect performance? |
| 📋 Strategy Recommendations | What should content teams do differently? |

---

## 💼 Business Requirements (Summary)

| Requirement | Description | Status |
|-------------|-------------|--------|
| BR-01 | Channel performance benchmarking | ✅ Done |
| BR-02 | Video age vs views analysis | ✅ Done |
| BR-03 | Daily view rate calculation | ✅ Done |
| BR-04 | Top channel identification | ✅ Done |
| BR-05 | Content strategy recommendations | ✅ Done |

---

## 🔄 Analytical Approach
Business Problem Defined
↓
Stakeholder Questions Identified
↓
Data Collected (800 Shorts, 552 Channels)
↓
PostgreSQL Database Setup
↓
SQL Analysis (Performance metrics)
↓
Power BI Dashboard Built
↓
Content Strategy Recommendations
↓
Insights for Decision-Making

---

## 🛠️ Technical Stack

| Layer | Technology |
|-------|------------|
| Database | PostgreSQL |
| Analysis | SQL (Joins, CTEs, Aggregations) |
| Visualization | Power BI Desktop |
| Metrics | Daily view rate, engagement ratios |
| Data Format | Channel and video performance data |

---

## 📊 Dataset Profile

| Field | Details |
|-------|---------|
| Total Videos | 800 YouTube Shorts |
| Total Channels | 552 channels |
| Date Range | 2025–2026 |
| Key Fields | Views, Age (days), Channel, Subscribers |
| Analysis Focus | Performance drivers identification |

## 🔍 Sample SQL Analysis

-- Video Age vs Daily View Performance
SELECT
    CASE
        WHEN age_days BETWEEN 0 AND 90
            THEN '0-90 Days (Fresh)'
        WHEN age_days BETWEEN 91 AND 180
            THEN '91-180 Days'
        WHEN age_days BETWEEN 181 AND 365
            THEN '181-365 Days'
        ELSE 'Over 1 Year'
    END AS age_category,
    COUNT(*) AS video_count,
    ROUND(AVG(views), 0) AS avg_total_views,
    ROUND(AVG(views / NULLIF(age_days, 0)), 2)
        AS avg_daily_views
FROM youtube_shorts
GROUP BY age_category
ORDER BY avg_daily_views DESC;

📋 Key Business Recommendation
Primary Recommendation
Prioritize fresh content (under 90 days) for maximum
daily view performance.

Videos in the 0–90 day window generate 4x higher daily
views compared to older content. Content teams should:

Maintain consistent publishing cadence
Promote new content aggressively in first 90 days
Archive or repurpose content beyond 90 days
Track daily view rate as primary KPI
Secondary Recommendations
Focus on channel consistency over viral attempts
Use daily view rate not total views as success metric
Benchmark against top 10% of channels in dataset
Re-upload strategy for evergreen content after 90 days
🚀 BA Skills Demonstrated
Skill	Evidence
Business Problem Framing	Defined content strategy questions
Stakeholder Analysis	Creators, marketers, brand managers
Requirements Definition	5 business requirements documented
Digital Media Domain	Content performance, engagement metrics
SQL Analysis	Age categorization, daily view calculations
KPI Design	Daily view rate as primary metric
Recommendations	Actionable content strategy advice
Data Storytelling	Findings framed for non-technical audience
📂 Repository Structure
text

YouTube-Shorts-Analysis/
│
├── 📄 Business_Context.md
├── 📊 Dashboard screenshots
├── 🔍 SQL queries
├── 📁 youtube_shorts_data.csv
└── 📖 README.md
🔗 Related Projects
Project	Domain	Link
India Job Market Analysis	Career Analytics / Full BA Case Study	View
Bitcoin Market Analysis	Financial Analytics	View
📧 Contact
Vasu Sharma
Business Analyst | SQL · Power BI · Digital Analytics · Agile

📧 vasu39419@gmail.com
💼 LinkedIn
🐱 GitHub

📜 Note
This is a self-directed portfolio project created to demonstrate
Business Analyst skills in digital media domain including
problem framing, stakeholder analysis, SQL analysis,
KPI design, and strategic recommendations for non-technical
stakeholders.

⭐ If this project demonstrates strong digital media BA
thinking, please consider starring this repository.
