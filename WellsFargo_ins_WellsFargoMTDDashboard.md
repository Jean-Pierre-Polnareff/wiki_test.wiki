# WellsFargo_ins_WellsFargoMTDDashboard

## Metadata

| Database | Schema | Procedure |
|----------|--------|------------|
| DW_STAGING | dbo | WellsFargo_ins_WellsFargoMTDDashboard |

## Description

This stored procedure generates a Month-to-Date (MTD) dashboard dataset for Wells Fargo operations by aggregating call, payment, and postdate data for employees in department 305. It begins by calculating the target month's start and end dates based on an input parameter or the current date. The procedure then creates temporary tables: #WFC_Agents (all agent-date combinations for the month), #WFC_Calls (aggregated call metrics like dialer/manual/inbound calls, RPC, talk times, and promises), #WFC_Payments (daily payment counts and amounts), and #WFC_PDC (deduplicated postdate counts and amounts). Finally, it inserts a consolidated dataset into WellsFargoMTDDashboard by joining these tables with employee and system time data, calculating derived fields such as total calls, talk time in hours, and promise amounts, while excluding specific employees. The output includes daily metrics per agent for reporting purposes, with error handling to capture procedural failures. The procedure ensures data is refreshed monthly by truncating the target table before insertion.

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
| @CurrentDate | DATETIME |
| @StartDate | DATETIME |
| @EndDate | DATETIME |

## Impacted Tables

| Table Name |
|------------|
| DW_MSTR_DM.dbo.Call_History_Fact |
| DW_MSTR_DM.dbo.LU_DATE |
| DW_MSTR_DM.dbo.LU_EMPLOYEE |
| DW_MSTR_DM.dbo.PAYMENT_FACT |
| DW_MSTR_DM.dbo.TBL_Customer_PostDates_History |
| DW_MSTR_DM.dbo.TblClientStreams |
| DW_MSTR_DM.dbo.UserTime |
| DW_MSTR_DM.dbo.WellsFargoMTDDashboard |