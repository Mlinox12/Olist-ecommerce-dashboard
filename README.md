# Olist E-Commerce Power BI Dashboard

An interactive, two-page Power BI executive and logistics dashboard built on the Olist Brazilian E-Commerce dataset (2016–2018). Designed with an app-like sidebar navigation rail, a cohesive Ocean & Slate color theme, a star-schema data model, and DAX-driven delivery SLA metrics.

## Dashboard Preview

### Executive Overview
High-level summary of revenue, order volume, average order value, month-over-month growth, top product categories, payment method mix, and revenue trends over time.

![Executive Overview](executive_overview.png)

### Logistics & Delivery Performance
Operational view tracking SLA compliance, average delivery times, late order volume, monthly on-time delivery trends, and state-by-state delivery bottlenecks.

![Logistics & Delivery Performance](logistics_delivery.png)

## Data Model
Built using a star-schema structure linking `clean orders`, `clean customers`, `clean order_items`, `clean order_payments`, `clean products`, `clean sellers`, a dedicated `Calendar` table, and a separate `_Measures` table for organized DAX calculations.

![Data Model View](model_view.png)

## Key Features
- **App-Rail Navigation:** Full-height left sidebar (`#E2E8F0` soft slate tint) with styled Page Navigator tabs (Default, Hover, and Selected states) and docked `Year` and `product_category` slicers.
- **Ocean & Slate Theme:** Unified color palette using Royal Blue (`#1E40AF`), Deep Navy (`#0F172A`), Slate Gray (`#64748B`), and Soft Gray canvas (`#F1F5F9`), paired with rounded white cards (`6 px` corners) and subtle drop shadows.
- **Executive KPIs:** Tracks **Total Revenue**, **Delivered Revenue**, **Average Order Value**, **Total Orders**, and **Revenue MoM %**.
- **Logistics & SLA Tracking:** Tracks **Total Orders**, **Avg Delivery Days**, **Late Orders**, and **On-Time Delivery %** across Brazilian states and monthly timelines.

## DAX Measures
Core calculations stored in the `_Measures` table include:
- `Avg Delivery Days`
- `On-Time Delivery %`
- `Late Orders`

## How to Use
1. Download `Olist_Ecommerce_Dashboard.pbix` from this repository.
2. Open the file in **Power BI Desktop**.
3. Use the left sidebar tabs to switch between **Executive Overview** and **Logistics & Delivery**.
4. Use the docked `Year` and `product_category` slicers on **Executive Overview** to explore performance across time periods and categories.

## Tech Stack
- **BI & Visualization:** Power BI Desktop
- **Data Modeling & Calculations:** Star Schema, DAX
- **Cloud Database (Production Target):** Azure SQL Database (`free-sql-db-2176362`)
