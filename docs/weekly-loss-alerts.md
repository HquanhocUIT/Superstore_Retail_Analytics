# Weekly loss-alert demo

The companion `superstore-loss-alerts` repository is local. Its private GitHub URL will be available after the destination is selected and the repo is pushed. It contains Docker Compose, read-only SQL, and an n8n workflow JSON for import.

## Setup

1. In the companion checkout, start Docker Desktop and run `docker compose config` followed by `docker compose up -d`. Open `http://127.0.0.1:5679`. The setup uses a named volume and the Asia/Ho_Chi_Minh timezone.
2. Import `workflows/weekly-loss-alerts.json`. In the Microsoft SQL node, select a read-only credential with your SQL host (sample `192.0.2.10`), port `1433`, target database (sample `Superstore_DW`), SQL login (sample `n8n_reader`), and your password. The target exposes `dbo.Fact` and `dbo.DimProduct`. The BI handover documents `dbo.FactSales` on the original warehouse. Confirm the target mapping and order-date key before running.
3. In **Telegram Send Message**, select a Telegram API credential with your bot token and replace `YOUR_CHAT_ID` with the target chat ID. Keep the SQL password and Telegram token in n8n Credentials. Keep Telegram deactivated until you are ready to send.
4. Execute the workflow manually with a Monday in 2017. SQL returns the inclusive start and end dates, subcategory, loss-line count, sales-line count, and loss rate. IF applies both thresholds to the counts. Telegram reports the period and metrics for every qualifying group.

## Reconcile BQ06 for the same week

1. In **Product Performance**, use the historical sales metrics **Loss Lines**, **Total Sales Lines**, and **Loss Rate**. In Power BI Desktop, add an inclusive filter on `DimDate[FullDate]` in the Filters pane for December 4–10, 2017. Clear unrelated filters and select **Office Supplies → Binders**.
2. Compare those figures with the output of the workflow’s SQL node and the Telegram message after delivery. The source CSV benchmark for Binders is **6 loss lines / 23 sales lines = 26.09%**. The shipped dashboard screenshot illustrates the all-years result, and the same-week Power BI comparison is pending. [Product Performance evidence](../evidence/power_bi/N7_03_Product_Performance.png)

| Check | Result |
| --- | --- |
| Docker Compose, n8n UI and readiness | Passed locally |
| Container to SQL Server TCP port | Connected |
| Workflow JSON import | Passed in an isolated n8n database |
| `SELECT DB_NAME()` and weekly query | Pending SQL credentials. CSV benchmark calculated independently |
| IF validation | In n8n, 6/23 and 5/20 went to True. The cases 4/20 and 10/19 went to False. SQL and Telegram were replaced with fixtures for this run |
| Telegram | HTTPS endpoint responded. Delivery and screenshot are pending bot credential, chat ID, and a manual test |
