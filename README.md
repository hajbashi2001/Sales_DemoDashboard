# Sales Performance & Profitability Dashboard

## Project Overview

This project presents an interactive Sales Performance and Profitability Dashboard designed to support strategic, tactical, and operational decision-making.

The solution integrates SQL Server for data preparation and ETL processes with Power BI for data modeling, DAX calculations, and interactive visualization.

The dashboard provides insights into sales performance, profitability, discount policies, regional performance, sales representatives, customer behavior, and product returns.

## Technologies & Tools

- **SQL Server:** Data extraction, transformation, cleaning, and preparation (ETL).
- **Power BI:** Data modeling, interactive dashboards, and data visualization.
- **DAX:** KPI calculations, time-based analysis, performance comparisons, and dynamic insights.

## Dashboard Structure

The dashboard consists of four analytical pages:

### 1. Executive Overview – Strategic Level

Provides a high-level overview of business performance through:

- Net Sales
- Gross Profit and Gross Profit Margin
- Average Discount Rate
- Return Rate
- Target Achievement
- At-Risk Customers

Includes monthly sales and profitability trends, period-over-period comparisons, and performance alerts to highlight critical business issues.

### 2. Profitability & Discount Analysis – Strategic / Tactical Level

Focuses on identifying profitability drivers and areas of potential revenue leakage.

Key analytical components:

- Profit bridge analysis (Waterfall)
- Regional sales and discount comparison
- Product sales volume vs. profit margin analysis
- Product profitability ranking
- Pricing and discount optimization opportunities

### 3. Regional & Sales Representative Performance – Tactical Level

Evaluates regional performance and sales team effectiveness.

Key analytical components:

- Monthly target achievement by region
- Sales representative performance analysis
- Sales vs. return rate comparison
- Discount and profitability evaluation
- Identification of underperforming regions and sales representatives

### 4. Action Center – Operational Level

Transforms analytical findings into actionable follow-up activities.

Includes:

- At-risk customer identification
- Comparison of customer purchasing trends
- Prioritization based on sales decline
- Identification of problematic products and return reasons
- Suggested follow-up actions for customers and sales teams

## Key Business Questions

The dashboard is designed to answer questions such as:

- Is sales growth translating into higher profitability?
- Which regions generate high sales but rely heavily on discounts?
- Which products have high sales volume but low profit margins?
- Which sales representatives have high sales and high return rates?
- Which regions consistently fail to achieve their targets?
- Which customers show signs of declining purchasing activity?
- Which products contribute most to customer returns?

## Technical Workflow

1. Data extraction from source datasets.
2. Data cleaning and transformation using SQL Server.
3. Preparation of analytical data structures.
4. Data modeling and relationship management in Power BI.
5. Development of DAX measures and business KPIs.
6. Design of interactive dashboards and analytical views.

## Project Objectives

- Improve sales performance monitoring.
- Identify profitability and discount inefficiencies.
- Evaluate regional and sales team performance.
- Detect customer retention risks.
- Support data-driven pricing and sales decisions.
- Convert business metrics into actionable insights.

## Project Files

- `Sales_DemoDashboard.pbix` – Power BI dashboard source file.
- `KPI_Documentation.md` – Business definitions and KPI calculation logic.

---

**Tools:** SQL Server | Power BI | DAX | ETL

**Project Focus:** Business Intelligence | Sales Analytics | Profitability Analysis | Performance Monitoring
