# Escape Away Baths — Analytics & Datamart

End-to-end analytics portfolio project for a small consumer products business.  
Built to support reporting on sales performance, customer behavior, product trends, and operational KPIs.

## What’s Included
- SQL Server datamart (star schema)
- Raw → Clean staging approach for ETL
- Reporting views for BI tools (Power BI / Qlik-ready)
- KPI definitions + data dictionary

## Core Business Questions
- What are top-selling products and scents by month/season?
- Who are repeat customers and what drives reorders?
- What channels drive revenue (events, online, referrals)?
- Which products have the best margin and lowest return rate?
- Inventory risk: what’s projected to stock out soon?

## Repo Structure
- `/sql` = schema, dimensions, facts, views, ETL stored procs
- `/docs` = KPI definitions, data dictionary, architecture notes
- `/data` = **sample** sanitized datasets only
- `/bi` = dashboards (optional)

## How to Run (Local)
1. Run scripts in `/sql/01_schema`
2. Load sample data from `/data/raw_sample`
3. Run ETL procs in `/sql/05_stored_procs_etl`
4. Connect BI tool to reporting views in `/sql/04_views_reporting`

## Notes
This repo uses **mock/sanitized** data for portfolio purposes.
