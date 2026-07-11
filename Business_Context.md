
# Business Context
## YouTube Shorts Performance Analysis

---

## 1. Business Problem

Content creators and digital marketing teams make content 
decisions based on instinct rather than data. Without 
structured analysis, they cannot identify what actually 
drives YouTube Shorts performance.

**Current challenges:**
- No structured view of what drives daily views
- Difficult to benchmark performance across channels
- Content age impact not understood or measured
- Strategy decisions based on guesswork

---

## 2. Business Objective

Deliver a structured digital media analytics dashboard that:

1. Identifies key drivers of YouTube Shorts performance
2. Quantifies the impact of video age on daily views
3. Benchmarks 552 channels for comparison
4. Delivers actionable content strategy recommendations

---

## 3. Stakeholders

| Stakeholder | Need | Priority |
|-------------|------|----------|
| Content Creators | Understand what drives views | High |
| Digital Marketers | Optimize content strategy | High |
| Brand Managers | Identify partnership channels | Medium |
| Strategy Teams | Market-wide trend analysis | Low |

---

## 4. Key Business Questions Answered

- Does video age affect performance?
  → **Yes. 0–90 days = 4x higher daily views**

- How many channels analyzed?
  → **552 channels benchmarked**

- How many videos analyzed?
  → **800 YouTube Shorts**

- What is the most important content metric?
  → **Daily view rate (not total views)**

- What is the primary strategic recommendation?
  → **Focus on fresh content and first 90-day promotion**

---

## 5. Solution Delivered

- PostgreSQL database with 800 Shorts records
- SQL analysis for performance metrics
- Age categorization (0–90, 91–180, 181–365, 365+ days)
- 4-page Power BI KPI dashboard
- Data-driven content strategy recommendations

---

## 6. Business Value

| Before | After |
|--------|-------|
| Strategy based on gut feel | Data-driven content decisions |
| No performance benchmarks | 552 channel comparison available |
| Total views as metric | Daily view rate as primary KPI |
| No age impact understanding | 4x performance difference identified |

---

## 7. Assumptions

- Data collected represents a snapshot of 2025–2026
- Views data is publicly available channel information
- Daily view rate calculated as total views divided by age
- Channels selected represent diverse content categories

---

## 8. Constraints

- Static dataset (not real-time YouTube API)
- Limited to 800 Shorts (not entire platform)
- No engagement data beyond views (no likes/comments)
- No revenue or monetization data

---

## 9. Analytical Methodology

1. Data collected from public YouTube channel data
2. Stored in PostgreSQL with proper schema
3. SQL queries written for:
   - Daily view rate calculation
   - Age category analysis
   - Channel benchmarking
   - Top performer identification
4. Power BI connected to PostgreSQL
5. KPI dashboard with 4 focused pages
6. Content strategy recommendations delivered

---

## 10. Primary Finding for Stakeholders

**Videos aged 0–90 days generate 4x higher daily views 
than older content.**

This finding directly informs content publishing strategy:

- Publish consistently to keep content fresh
- Promote aggressively in first 90 days
- Use daily view rate as the primary success KPI
- Consider re-upload or refresh strategy for older content

> This analysis is based on a curated dataset of 800 
> Shorts across 552 channels and represents a snapshot 
> of 2025–2026 performance data.
