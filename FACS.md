# FACS ETL Processes

## INDEX

| Content | Description |
|--------|------------|
| 1 | Data Source |
| 2 | Base tables |
| 3 | Source mapping |
| 4 | Environments Involved |
| 5 | Jobs Involved |
| 6 | Steps involved |
| 7 | SSIS Packages |
| 8 | T-SQL Scripts |
| 9 | FACS Schema ER SVG |

---

## Data Sources:

## Base tables:

## Source Mapping:

## Environments Involved:
SSIS

---

## Jobs involved:

All involved timings are of Central Time (US & Canada)

### DW_Daily Update:
- Trigger Name: dw_daily_update_130am  
- Trigger Time: Occurs every day at 1:30:00 AM  

### LiveVox Northland Call Import:
- Trigger Name: LiveVox Northland Call – Daily  
- Trigger Time: Occurs every 2 hour(s) between 12:00:00 PM and 2:30:59 PM  

### PostDates:
- Trigger Name: PostDates – Daily  
- Trigger Time: Occurs every 20 minute(s) between 7:40:00 AM and 10:00:10 AM  

---

## Steps involved:

### Job - DW_Daily_Update:

| Steps | Type | On Success | On Failure |
|------|------|------------|------------|
| FileTransfer_UnMapDrive | SSIS Package | Next step | Quit and report Failure |
| FileTransfer_MapDrive | SSIS Package | Next step | Quit and report Failure |
| Start DW_Import_Status | T-SQL Script | Next step | Quit and report Failure |
| DW_Daily_Extraction | SSIS Package | Next step | Quit and report Failure |
| DW_Daily_Stage_Customer | SSIS Package | Next step | Quit and report Failure |
| [[TblClientStreams] New ClientID Alert](wiki/pTblClientStreams_NewClient_Email) | T-SQL Script | Next step | Next step |
| DW_Daily_Stage_Validation | SSIS Package | Next step | Quit and report Failure |
| DW_Daily_Load_Pymt_Facts | SSIS Package | Next step | Quit and report Failure |
| DW_Daily_Load_Dim_Fact | SSIS Package | Next step | Quit and report Failure |
| End DW_Import_Status | T-SQL Script | Next step | Quit and report Failure |
| PreviousPayerExport | SSIS Package | Next step | Quit and report Failure |
| GetTextData_PRHST | SSIS Package | Next step | Quit and report Failure |
| GetTextData_CHKPFC | SSIS Package | Next step | Quit and report Failure |
| Check whitelisting DUPS (LU_WHITELISTED) | T-SQL Script | Next step | Quit and report Failure |
| [usp_RptART_MTDDailyProduction](wiki/usp_RptART_MTDDailyProduction) | T-SQL Script | Next step | Quit and report Failure |
| [WellsFargo_ins_WellsFargoMTDDashboard](wiki/WellsFargo_ins_WellsFargoMTDDashboard) | T-SQL Script | Next step | Quit and report Failure |
| usp_RptAcctOpportunity | T-SQL Script | Next step | Quit and report Failure |
| RPT_Todds_RPT_PlacementHistory | T-SQL Script | Next step | Quit and report Failure |
| usp_Client_KPI_Scorecard | T-SQL Script | Next step | Quit and report Failure |
| usp_collector_buster | T-SQL Script | Next step | Quit and report Failure |
| usp_Collector_Buster_wClient | T-SQL Script | Next step | Quit and report Failure |
| usp_Insert_TblRptAgentScorecard | T-SQL Script | Next step | Quit and report Failure |
| RPT_Complaint_Buster_Daily | T-SQL Script | Next step | Quit and report Failure |
| usp_RptLetterBuster_ResponseRates | T-SQL Script | Next step | Quit and report Failure |
| rpt_FACS_Letter_Daily | T-SQL Script | Next step | Quit and report Failure |
| sp_insert_RPT_client_gold_unit_cost_report | T-SQL Script | Next step | Quit and report Failure |
| RPT generation | T-SQL Script | Next step | Quit and report Failure |
| sp_ins_RPT_FACS_Client_Placement_History | T-SQL Script | Next step | Quit and report Failure |
| Check PostDates Job Schedule | T-SQL Script | Next step | Next step |
| FACS_InventoryCT | SSIS Package | Quit the job reporting success | Quit and report Failure |

---

### Job - LiveVox Northland Call Import:

| Steps | Type |
|------|------|
| UnMap | SSIS Package |
| Map | SSIS Package |
| LiveVox_NorthlandCall | SSIS Package |
| 40_Letter_Report_Artiva | T-SQL Script |
| ETLAuditFileTransfer Status | T-SQL Script |
| Missing Accounts email alert | T-SQL Script |
| sp_insert_fact_dial_excpt_cfpb_facs | T-SQL Script |
| sp_insert_fact_dial_excpt_FACS | T-SQL Script |
| sp_insert_fact_dial_excpt_compliance_check_facs | T-SQL Script |
| sp_insert_fact_dial_excpt_FACS_call_attempts | T-SQL Script |
| sp_insert_fact_dial_excpt_cfpb_FACS_call_attempts | T-SQL Script |
| sp_ins_FACS_firstrpc | T-SQL Script |
| sp_ins_FACS_firstrpc_day | T-SQL Script |
| sp_ins_client_Citi_callsbystate | T-SQL Script |
| usp_RPT_email_firstmo_unq_ins | T-SQL Script |
| usp_RPT_Agent_Calltimes_ins | T-SQL Script |
| usp_RPT_CallActivity_ins | T-SQL Script |
| rpt_FACS_Todds_RPT_BATCH_ANALYZER_Weekly (DAILY) | T-SQL Script |
| Calls Acct_Worked Monthly and usp_RPT_Client_KPI_ScoreCard_ins | T-SQL Script |
| Report_ins_DialerExceptionClientSpecific | T-SQL Script |
| sp_ins_RPT_DialerExceptionClientSpecific | T-SQL Script |
| RPT_client_USAA_cv19_ins | T-SQL Script |
| sp_insert_kpi_rpt | T-SQL Script |
| usp_Collector_Buster_wClient | T-SQL Script |
| RPT_Daily_CurrentPayers | T-SQL Script |
| Radius_upd_DimCustomerSummary | T-SQL Script |
| Radius_upd_DimCustomerSummary_MTD_fields | T-SQL Script |
| sp_RPT_Batch_Inv_Performance | T-SQL Script |
| usp_RPT_Active_Inv_Performance_currmo_facs | T-SQL Script |
| usp_RPT_Active_Inv_Performance_lastmo_facs | T-SQL Script |
| sp_insert_fact_usaa | T-SQL Script |
| sp_insert_mul_rpc_data | T-SQL Script |
| sp_insert_mul_rpc_data_facs | T-SQL Script |
| usp_RPT_SMS_Threshold_Excpt | T-SQL Script |
| ClientExport_OneMain_SMS | SSIS Package |
| sp_insert_RPT_client_Harvest_KPI | T-SQL Script |
| sp_ins_RPT_calls_for_callminer | T-SQL Script |

---

### Job – PostDates:

| Steps | Type |
|------|------|
| FileTransfer_UnMapDrive | SSIS Package |
| FileTransfer_MapDrive | SSIS Package |
| PostDates | SSIS Package |
| missing FACS postdates | T-SQL Script |
| CLIENT_ANALYTICS..usp_Insert_Tbl_PostDates_Snapshot | T-SQL Script |
| usp_Insert_RPT_Postdate_12Mth | T-SQL Script |
| Report_ins_RevenuePDCReport | T-SQL Script |
| RPT MTD Revenue PDC Budget | T-SQL Script |
| usp_Insert_RPT_POSTDATED_CHECKS | T-SQL Script |
| usp_Insert_RPT_Promise_Summary | T-SQL Script |
| usp_Insert_RPT_POSTDATED_CHECKS_UNIQUE_ACCTS | T-SQL Script |
| usp_Insert_RPT_Postdate_25Mth_USBank | T-SQL Script |

---

## Connection Details:

## Packages:

### FileTransfer_UnMapDrive:
Runs: