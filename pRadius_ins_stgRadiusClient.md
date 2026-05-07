# pRadius_ins_stgRadiusClient

## Metadata

| Database | Schema | Procedure |
|----------|--------|------------|
| DW_STAGING | dbo | pRadius_ins_stgRadiusClient |

## Description

The stored procedure pRadius_ins_stgRadiusClient manages the ingestion and staging of client radius data from flat files into a data warehouse staging environment. It begins by clearing three staging tables (dfRadiusClient, dfRadiusClientAMEX, dfRadiusClientARTIVA) to remove previous data. Based on the source system parameter (@aiKeySourceSystem), it dynamically loads the input file (specified by @avFeedName) into either dfRadiusClientAMEX (for source system 3) or dfRadiusClientARTIVA (for other systems) using a BULK INSERT operation with CSV format. 

After loading, it updates the ETLauditHistory table with the total raw row count (sum of rows from both AMEX and ARTIVA tables, which at this point reflects only the loaded table since the other remains empty). Next, it inserts data into dfRadiusClient from the view vwRadiusClient, which likely combines data from the source-specific staging tables, while embedding the feed name and audit history key. 

The procedure then processes this data to retain only the most recent record per client and source system: it uses ROW_NUMBER() to rank records by DataSourceFileName descending (prioritizing newer files) within partitions of ClientId and SourceSystem (after null-safe string conversion), truncates the stgRadiusClient table, and inserts only the top-ranked records (RowNumber = 1) into stgRadiusClient. Finally, it updates ETLauditHistory with the count of staged rows and returns success. 

If any error occurs during execution, it captures the error, updates ETLauditHistory with the error message, and triggers a high-priority email alert to the DW team containing the error details and a reference to the audit history record for troubleshooting, then returns failure. This ensures robust data loading with duplicate resolution, audit tracking, and proactive error notification.

## Declared Variables

| Variable | Data Type |
|----------|----------|
| @vInsert | VARCHAR(1000) |
| @vSubject | VARCHAR(500) |
| @vError | VARCHAR(8000) |

## Impacted Tables

| Table Name |
|------------|
| DW_MSTR_DM.dbo.ETLauditHistory |
| DW_STAGING.dbo.dfRadiusClientAMEX |
| DW_STAGING.dbo.dfRadiusClientARTIVA |
| DW_STAGING.dbo.vwRadiusClient |
| DW_Staging.dbo.dfRadiusClient |
| DW_Staging.dbo.stgRadiusClient |

## Structural diagram

```mermaid
flowchart LR
    CSV["Flat File CSV"]
    BULK["Raw Staging\nARTIVA or AMEX"]
    VIEW["vwRadiusClient\nview"]
    DF["dfRadiusClient"]
    STG["stgRadiusClient"]
    ETL["ETLauditHistory"]

    CSV --> BULK --> VIEW --> DF --> STG
    DF -->|NumRaw| ETL
    STG -->|NumStg| ETL
```