# usp_RptART_MTDDailyProduction

## Metadata

| Database | Schema | Procedure |
|----------|--------|------------|
| DW_MSTR_DM | dbo | usp_RptART_MTDDailyProduction |

## Description

This stored procedure refreshes a reporting table that aggregates call‑center activity for a given month, making the data ready for the ART_MTDDailyProductionDashboard report. It begins by initializing control variables, determining the start and end dates based on an optional input (defaulting to the first day of the previous month), and setting up error‑handling blocks. Inside a TRY block, the procedure first truncates the target table to remove any existing rows, then populates it with a summarized view of call facts. It joins the CALL_HISTORY_FACT table with customer, date, client‑stream, and employee lookup tables, applying NOLOCK hints to reduce locking contention. The WHERE clause filters records to the date range defined by @StartDate and @EndDate. The SELECT statement groups the data by client, stream, employee, throwing agent, department, call date, month date, and CGPOOL, and computes a variety of metrics: total call counts, manual versus dialer versus inbound call and connect counts, RPC‑related counts, adjusted RPC indicators, promise‑related counts and amounts, and promise‑kept counts and amounts, using conditional aggregation (CASE expressions). After the insert, it reports how many rows were added. If any error occurs, the CATCH block captures error details, constructs a formatted message that includes the procedure name, step, line number, and error specifics, and re‑raises the error. Finally, it resets NOCOUNT and returns the procedure’s status code. Overall, the procedure provides a refreshed, month‑level snapshot of call performance for downstream reporting.

## Declared Variables

| Variable | Data Type |
|----------|----------|
| @SpName | VARCHAR(60) |
| @ErrNum | INT |
| @ErrMsg | VARCHAR(MAX) |
| @LineNum | INT |
| @ErrorMessage | VARCHAR(MAX) |
| @Sp_ReturnCode | INT |
| @Step | VARCHAR(150) |
| @CurrentDateTime | DATETIME |
| @StartDate | DATETIME |
| @EndDate | DATETIME |
| @RecordCountMessage | VARCHAR(512) |

## Impacted Tables

| Table Name |
|------------|
| DW_MSTR_DM.dbo.CALL_HISTORY_FACT |
| DW_MSTR_DM.dbo.LU_CUSTOMER |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.LU_EMPLOYEE |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.TblRptART_MTDDailyProduction |