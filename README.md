Task 4: Dashboard Design — Sales & Profit Performance Dashboard

**Internship:** Data Analyst Internship, Elevate Labs
**Tools used:** Power BI Desktop (Power Query, DAX)
**Dataset:** [Add your chosen Kaggle dataset name + link here, e.g. "Sample Superstore Sales Dataset"]

## Objective
Design an interactive dashboard for business stakeholders that summarizes sales, profit, and growth performance and lets users explore the data through filters.

## What I Did
1. **Sourced & cleaned the data** — downloaded a Sales/Financial dataset from Kaggle and cleaned it in Power Query (handled blanks/duplicates, fixed data types, created a proper Date table).
2. **Defined KPIs** — Total Sales, Total Profit, Profit Margin %, Order Count, and Sales Growth (MoM/YoY), built as DAX measures.
3. **Built visuals**
   - KPI cards for the headline totals
   - A time-series line chart (monthly/quarterly trend of Sales & Profit)
   - Bar charts breaking sales/profit down by Region and Category
   - Slicers for Region, Category, Segment, and Date range
4. **Applied a consistent color theme** across all visuals for a polished look.
5. **Added navigation** using bookmarks + buttons to switch between an Overview page and a Trend/Detail page.

## Key Insights
- [Insight 1 — e.g. which region/category drives the most sales]
- [Insight 2 — e.g. where profit margin is highest/lowest and why]
- [Insight 3 — e.g. growth trend over the period]

## Files in this Repo
| File | Description |
|---|---|
| `dashboard.pbix` | Power BI dashboard file |
| `dataset/` | Raw and/or cleaned dataset used |
| `screenshots/` | PNG screenshots of each dashboard page |
| `Task4_Dashboard_Summary.pptx` | PPT summary of the dashboard (objective, KPIs, walkthrough, insights) |

## Interview Questions & Answers

**1. What are the key elements of a dashboard?**
KPI cards/summary metrics, charts (trend, comparison, distribution), filters/slicers, a clear layout/navigation, and a consistent visual theme — all designed around the questions the audience needs answered.

**2. What is a KPI?**
A Key Performance Indicator — a measurable value (e.g. Total Sales, Profit Margin) that shows how effectively a business is achieving an objective.

**3. What are slicers in Power BI?**
Visual filter controls (e.g. Region, Category, Date) that let users interactively narrow down the data shown across all visuals on a report page.

**4. Difference between Power BI and Tableau?**
Power BI is tightly integrated with the Microsoft ecosystem (Excel, Azure), uses DAX for calculations, and has a free desktop version — generally considered easier to learn. Tableau is platform-agnostic, known for more advanced/flexible visual customization, and is often preferred for large-scale enterprise visualization, though its licensing is typically costlier.

**5. How do you make a dashboard interactive?**
By adding slicers/filters, drill-through pages, cross-highlighting (clicking one chart filters the others), tooltips, and bookmark-based navigation buttons.

**6. How do you deal with large datasets in dashboards?**
Aggregate data where possible, use star-schema data modeling, import only necessary columns, use DirectQuery/incremental refresh for very large sources, and optimize DAX measures to avoid slow calculations.

**7. What chart types do you use for trend analysis?**
Line charts and area charts are the standard choice for showing change over time; combo charts (line + column) are useful when comparing a trend against a volume metric.

