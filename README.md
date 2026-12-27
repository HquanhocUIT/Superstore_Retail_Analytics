# Superstore Sales Analytics & Automated Loss Alerts

A two-person retail analytics project that tracks sales, profit, and loss-making sales lines. Power BI shows where losses concentrate. A manual n8n workflow is configured to alert Telegram when a product subcategory crosses the weekly loss threshold.

**My role — Quân.** I built the SSAS, MDX, and Excel analysis, prepared the time-based ML splits, and implemented feature selection and Random Forest. My teammate Nguyên led the SQL Server warehouse, SSIS, Power BI, and KNN. We agreed on KPI definitions and cross-checked results together. [Project responsibilities](project_rules.md)

**See the demo** · [Executive Overview](evidence/power_bi/N7_01_Executive_Overview.png) · [Product Performance and losses](evidence/power_bi/N7_03_Product_Performance.png) · [Walkthrough](docs/N10_DEMO_DEFENSE_GUIDE.md)

[![Power BI Executive Overview showing retail sales, profit, orders, and loss rate](evidence/power_bi/N7_01_Executive_Overview.png)](evidence/power_bi/N7_01_Executive_Overview.png)

## My Contributions

- Built the **SSAS Multidimensional** analysis, used MDX to answer ten business questions, and built Excel Pivot views for time, category by region, and shipping mode. [Cube structure](evidence/ssas/SSAS_02_Cube_Structure.png) · [MDX results](evidence/mdx/) · [Excel comparison](evidence/final/N10_Excel_Documentary_Comparison.csv)
- Prepared reusable **time-based split files** and implemented **permutation importance** on the validation set and Random Forest variants with and without Weekday. [Split script](dataset/splits/make_splits.py) · [Feature selection](data_mining/src/feature_selection/rank_features.py) · [Random Forest code](data_mining/src/random_forest/)
- Worked with Nguyên to define KPI grain and acceptance criteria, then reconcile results under the same filters. [KPI and project rules](project_rules.md) · [Acceptance checklist](docs/acceptance_checklist.md) · [Final acceptance results](evidence/final/N10_Final_System_Acceptance.csv)

## Architecture & Project Walkthrough

```mermaid
flowchart LR
    CSV["Superstore CSV"] --> SSIS["SSIS staging and ETL"]
    SSIS --> DW["SQL Server data warehouse"]
    DW --> SSAS["SSAS Multidimensional cube"]
    SSAS --> MDX["MDX queries"]
    SSAS --> Excel["Excel PivotTables"]
    DW --> PBI["Power BI Import and DAX"]
    CSV --> Python["Python historical loss classification"]
    Python -->|"Prediction CSVs joined on RowID"| PBI
    DW -->|"Read-only weekly query"| N8N["n8n on Docker"]
    N8N -.->|"HTTPS delivery pending"| TG["Telegram Bot API"]
```

| Component | Data path and evidence |
| --- | --- |
| SSIS and SQL Server | [Source CSV](dataset/raw/Superstore.csv) · [SSIS staging and full refresh](evidence/ssis/N4_18_Final_Control_Flow.png) · [warehouse fact and six dimensions](dataset/dictionary/N2_SCHEMA_AND_DATA_DICTIONARY.md). |
| SSAS, MDX, and Excel | The [SSAS cube](evidence/ssas/) reads the warehouse. [MDX](evidence/mdx/) queries the cube, and Excel PivotTables connect to it. The [Excel comparison](evidence/final/N10_Excel_Documentary_Comparison.csv) records archived workbook values against DAX. Live cube and workbook reruns await handoff. |
| Power BI | Imports directly from the warehouse and calculates KPIs in DAX. The ML pages also load prediction CSVs joined to fact rows by RowID. [Import model](docs/N6_POWER_BI.md) · [Dashboard validation](docs/N7_POWER_BI.md) · [ML pages](docs/N9_ML_INTEGRATION.md) |
| Python | Reads the raw CSV and sets the label to `IsLoss = 1` when `Profit < 0`. It trains on 2014–2015, selects settings on 2016, refits on 2014–2016, and evaluates on 2017. [Loader](data_mining/src/common/load_data.py) · [Experiment configuration](config/experiment.json) · [Evaluation code](data_mining/src/integration/compare.py) |
| n8n and Telegram | A manual run reads a seven-day window from SQL Server. The workflow sends one HTTPS Telegram message per `SubCategory` with **at least 20 sales lines** and **more than 20% loss lines**. [Setup and weekly comparison](docs/weekly-loss-alerts.md) |

The ML feature list excludes Profit, IsLoss, row and order IDs, and actual Ship Date. The splits are disjoint by Row ID and Order ID. Sales is assumed available at order time, and 2017 results had been observed in earlier exploratory work. In the archived 2017 evaluation of 3,312 lines, including 620 losses, the validation-selected **Random Forest with 16 features scored 83.50% loss-class F1**. KNN with 15 features scored **82.31%**. [Comparison CSV](evidence/ml_integration/N9_01_Model_Comparison.csv) · [Evaluation protocol](docs/N9_ML_INTEGRATION.md)

## Business Questions & Evidence

The warehouse has **9,994 sales lines** and **5,009 distinct orders**. Loss rate divides loss lines by sales lines. Order volume counts distinct Order IDs. [Warehouse and Power BI reconciliation](docs/reconciliation.csv)

SQL and Power BI DAX passed the [ten-question comparison](evidence/power_bi/N7_08_Business_Question_Validation.csv). Each MDX link opens archived cube evidence. Live SSAS and Excel checks remain pending in the [final acceptance log](evidence/final/N10_Final_System_Acceptance.csv).

| ID | Business question | KPI | Evidence |
| --- | --- | --- | --- |
| BQ01 | Which month had the highest sales? | Sales by year-month | [MDX](evidence/mdx/BQ01_MDX_Sales_By_Month.png) |
| BQ02 | Which quarter had the highest profit? | Profit by year-quarter | [MDX](evidence/mdx/BQ02_MDX_Profit_By_Quarter.png) |
| BQ03 | Which region had the highest profit margin? | Profit ÷ sales | [MDX](evidence/mdx/BQ03_MDX_Profit_Margin_By_Region.png) |
| BQ04 | Which state had the most loss lines? | Count of loss lines | [MDX](evidence/mdx/BQ04_MDX_Loss_Lines_By_State.png) |
| BQ05 | Which product category generated the most sales? | Sales by category | [MDX](evidence/mdx/BQ05_MDX_Sales_By_Category.png) |
| BQ06 | Which subcategory had the highest loss rate? | Loss lines, sales lines, loss rate | [MDX](evidence/mdx/BQ06_MDX_Loss_Rate_By_Subcategory.png) · [Power BI](evidence/power_bi/N7_03_Product_Performance.png) |
| BQ07 | How did loss rates vary by discount band? | Loss rate and sales-line count | [MDX](evidence/mdx/BQ07_MDX_Loss_Rate_By_Discount_Group.png) |
| BQ08 | Which Furniture discount bands had negative total profit? | Sum of profit by discount band | [MDX](evidence/mdx/BQ08_MDX_Furniture_Negative_Profit.png) |
| BQ09 | Which customer segment contributed the most profit? | Profit by segment | [MDX](evidence/mdx/BQ09_MDX_Profit_By_Segmen.png) |
| BQ10 | Which shipping mode handled the most orders? | Distinct order count | [MDX](evidence/mdx/BQ10_MDX_Orders_By_Ship_Mode.png) · [Excel comparison](evidence/final/N10_Excel_Documentary_Comparison.csv) |

**BQ06 in practice.** Across 2014–2017, SQL and Power BI both found **Tables** had the highest subcategory loss rate at **63.64% (203 of 319 sales lines)**. That makes Tables a candidate for reviewing pricing and serving costs. For the alert demo, the same KPI is calculated for **December 4–10, 2017**. The source CSV gives **Binders 26.09% (6 of 23 sales lines)**. Apply the same dates and subcategory in Power BI to compare the counts after the SQL run. The live weekly query and Telegram delivery are pending. [SQL–DAX evidence](evidence/power_bi/N7_08_Business_Question_Validation.csv) · [Weekly test status](docs/weekly-loss-alerts.md)

![Power BI Product Performance page with the BQ06 subcategory loss-rate matrix](evidence/power_bi/N7_03_Product_Performance.png)

## Skills Demonstrated

- **Data Analyst.** Used SQL and DAX to reconcile loss-rate numerators and denominators, separated sales-line and order grain, and used the product matrix to identify a subcategory for margin review. [Warehouse validation SQL](scripts/warehouse/validate_warehouse.sql) · [SQL–DAX detail](evidence/power_bi/N7_SQL_DAX_Detail.csv)
- **IT Business Analyst.** Turned reporting questions into KPI definitions and testable acceptance criteria. The weekly alert has an explicit volume floor and a strict percentage threshold, with checks for 19 lines and exactly 20%. [BI acceptance criteria](docs/acceptance_checklist.md) · [Alert acceptance checks](docs/weekly-loss-alerts.md)

## Run Locally

This portfolio contains a snapshot of the team’s [original BI repository](https://github.com/HquanhocUIT/Business-Intelligence), including the evidence and experiment files used above.

1. **Browse the portfolio** using the [dashboard screenshots](evidence/power_bi/), [MDX results](evidence/mdx/), or [demo walkthrough](docs/N10_DEMO_DEFENSE_GUIDE.md).
2. **Rebuild the BI path** with SQL Server and SSMS, Visual Studio/SSDT with SSIS and Analysis Services projects, Excel, and Power BI Desktop. Obtain the deliverables listed in the [handover](docs/N10_SUBMISSION_MANIFEST.md). Restore the warehouse or run the SSIS project against the source CSV. Point the SSAS data source to your SQL Server instance, deploy and process the cube, then connect MDX in SSMS and Excel to that SSAS instance. In Power BI, set `WarehouseServer`, `WarehouseDatabase`, and `MLArtifactFolder` and refresh. [Tool versions](docs/tool_versions.md) · [Receiver setup](docs/N10_SUBMISSION_MANIFEST.md#receiver-setup)
3. **Reproduce the ML results** with Python 3.11 x64 and `python -m pip install -r requirements.txt`. Follow the [KNN run instructions](docs/N8_KNN.md) and [model comparison run instructions](docs/N9_ML_INTEGRATION.md).
4. **Try the alert** with Docker Desktop and the separate `superstore-loss-alerts` checkout. Run `docker compose up -d`, open `http://127.0.0.1:5679`, and configure your SQL and Telegram credentials in n8n. The private GitHub destination is pending. [Alert setup and verification](docs/weekly-loss-alerts.md)
