# CRM Sales Performance Dashboard | Power BI

## Project Overview

This project involves developing an interactive CRM Sales Performance Dashboard using Microsoft Power BI to analyse sales performance, monitor the sales pipeline, and evaluate team productivity.

The dashboard provides sales managers with a consolidated view of key sales metrics, including revenue, deal conversion, pipeline value, and team performance. It enables users to compare quarterly results, identify sales trends, and evaluate individual and team contributions through interactive visualizations.

## Business Objectives

- Monitor current-quarter sales performance against targets.
- Compare current-quarter performance with the previous quarter.
- Analyse deal conversion rates and sales pipeline health.
- Evaluate sales performance across teams and individual sales representatives.
- Identify high-potential opportunities and deals requiring attention.
- Track revenue contributions across accounts and products.
- Support data-driven sales planning and decision-making.

## Dataset Description

The project uses four datasets representing different aspects of the CRM sales process.

| Dataset | Description |
|---|---|
| Accounts | Contains customer account details, including industry, annual revenue, employee count, and headquarters. |
| Products | Contains product information, product series, and suggested prices. |
| Sales Teams | Contains sales representative details, team assignments, managers, and regional offices. |
| Sales Pipeline | Contains deal-level information, including account, product, sales agent, deal stage, close date, and deal value. |

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and data visualization.
- **DAX** – Calculated measures, KPI development, and conditional formatting.
- **Power Query** – Data cleaning and transformation.
- **Data Modelling** – Establishing relationships between multiple datasets.

## Dashboard Pages

### 1. Current Quarter Performance

Provides an overview of current-quarter sales performance for the selected sales manager.

**Key Features:**
- Current-quarter sales performance.
- Previous-quarter sales comparison.
- Average sales team performance.
- Key sales performance indicators.
- Interactive sales manager selection.
  
![Current Quarter Performance](images/Screenshot%202026-12-27%20173318.png)

### 2. Potential to Close

Provides insights into the sales pipeline and opportunities that have the potential to convert into successful deals.

**Key Features:**
- Open pipeline analysis.
- Opportunity stage distribution.
- Potential deal value.
- Analysis of opportunities across sales teams.
  
![Potential to Close](images/Screenshot%202026-12-27%20173625.png)

### 3. Performance by Team

Evaluates sales performance across different teams and individual sales representatives.

**Key Features:**
- Team-wise sales performance.
- Sales representative performance comparison.
- Revenue contribution by team.
- Conversion rate analysis.
 ![Performance By Time](images/Screenshot%202026-12-27%20173549.png)

### 4. Performance Over Time

Analyses historical sales performance to identify trends and changes across reporting periods.

**Key Features:**
- Sales trends over time.
- Quarterly performance analysis.
- Historical revenue comparisons.
- Sales performance trends across different periods.
  ![Performance over Time](images/Screenshot%202026-12-27%20173449.png)

### 5. Current Quarter Sales

Provides a detailed breakdown of sales generated during the current quarter.

**Key Features:**
- Sales analysis by account.
- Product-wise sales performance.
- Team-wise sales breakdown.
- Detailed revenue analysis using interactive filters.
  ![Current Quarter Sales](images/Screenshot%202026-12-27%20173355.png)

## Key Performance Indicators (KPIs)

- Total Sales
- Sales Target Achievement
- Conversion Rate
- Won Deals
- Lost Deals
- Open Pipeline Value
- Average Deal Value
- Quarterly Sales Performance

## Technical Implementation

- Created DAX measures to calculate sales KPIs and business metrics.
- Developed conversion rate calculations based on won and lost opportunities.
- Implemented current-quarter and previous-quarter performance comparisons.
- Used dynamic filtering to analyse performance by sales manager and team.
- Applied DAX-based conditional formatting to highlight selected sales teams.
- Configured synchronized slicers across report pages for consistent filtering.
- Designed interactive visualizations to support detailed sales analysis.

## Key Learnings

- Data modelling using multiple related datasets.
- Writing DAX measures for business KPI calculations.
- Analysing CRM sales pipeline and opportunity stages.
- Implementing time-based sales comparisons.
- Developing interactive Power BI dashboards.
- Applying conditional formatting using DAX.
- Translating business requirements into meaningful visualizations.

## Project Outcome

Developed a five-page interactive Power BI dashboard that enables sales managers to monitor quarterly performance, evaluate team productivity, analyse sales opportunities, and understand revenue trends. The dashboard provides actionable insights to support sales monitoring and management decision-making.
