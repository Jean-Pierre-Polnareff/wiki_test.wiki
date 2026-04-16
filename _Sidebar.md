# pTblClientStreams_NewClient_Email

## Metadata

| Database | Schema | Procedure |
|----------|--------|------------|
| DW_STAGING | dbo | pTblClientStreams_NewClient_Email |

## Description

The stored procedure pTblClientStreams_NewClient_Email identifies client IDs that are present in the LU_Customer table but missing from the TblClientStreams table, or alternatively, extracts client IDs from TblClientStreams where the Parent column is null, and then notifies stakeholders via email. It begins by enabling SET NOCOUNT ON to suppress row‑count messages and then drops two temporary tables, ##_New_Client__IDs_in_TCS_ and ##NewClientIDsinTCS, ensuring a clean state. It populates ##_New_Client__IDs_in_TCS_ with the Client_ID from LU_Customer that do not have a matching entry in TblClientStreams, counting how many LU_Customer rows correspond to each missing Client_ID. If any rows are found, it inserts those Client_ID values together with the current date into TblClientStreams and sends an email using sp_send_dbmail, attaching the result set from ##_New_Client__IDs_in_TCS_ as the query output. If no missing IDs are discovered, the procedure instead selects all Client_ID values from TblClientStreams where Parent is null into ##NewClientIDsinTCS; if this set is not empty, it emails that list. In both branches, the email is marked high importance, sent to specified recipients with a copy to dw@radiusgs.com, and includes a header row in the result set. The procedure thus automates detection and reporting of new or parent‑less client IDs, ensuring the TblClientStreams table stays synchronized with LU_Customer and prompting appropriate follow‑up.

## Declared Variables

| Variable | Data Type |
|----------|----------|
| None | None |

## Impacted Tables

| Table Name |
|------------|
| DW_MSTR_DM.dbo.LU_Customer |
| DW_MSTR_DM.dbo.TblClientStreams |