# YouTube Shorts Performance Analysis Dashboard 📊

An interactive 4-page Power BI dashboard analyzing engagement metrics, growth velocity, and performance trends of YouTube Shorts across 552 unique channels.

## 💡 Key Project Insights
* **Total Scope:** Tracked **800 distinct videos** totaling over **23 Billion views**.
* **High Engagement:** Calculated an overall average engagement rate of **6.79%**, easily outperforming the initial 3% KPI benchmark target.
* **Virality Analysis:** Isolated top-tier growth channels, identifying *Sierra & Rhia FAM* as the volume leader with 2.14 Billion views.

## 🛠️ Dashboard Architecture (4 Pages)
1. **YouTube Shorts Performance Analysis:** Executive summary mapping macro metrics, views vs. target KPI gauges, and basic content timelines.
2. **Engagement Analysis:** Statistical drill-down examining relationships between user actions, comment volume ratios, and descriptions.
3. **Growth Velocity:** Tracking top individual video spikes, highest single-day views (reaching 7.05M), and performance declines over aging matrices.
4. **Channel Performance Analysis:** Granular tabular cross-filtering dashboard tracking full summary metrics across the Top 20 ranking channels.

## 🧠 DAX Formulations Implemented
* **Dynamic Age Groups:** Segmented content lifecycles via conditional logic parameters:
```dax
Age_Group = 
IF(
    'YouTube_Shorts_Engagement_and_Growth_Data'[Age_In_Days] < 90, 
    "New (0-90 days)",
    IF(
        'YouTube_Shorts_Engagement_and_Growth_Data'[Age_In_Days] < 365, 
        "Mid (90-365 days)", 
        "Old (365+ days)"
    )
)
```

## ⚙️ Project Tech Stack
* **Tool:** Microsoft Power BI Desktop
* **Language:** DAX (Data Analysis Expressions)
* **Dataset Source:** CSV/Excel flat metadata metrics sheet

