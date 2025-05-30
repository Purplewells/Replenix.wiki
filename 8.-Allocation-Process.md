# Transfer Allocation Process Overview
This document provides an overview of the automated inventory transfer allocation process, primarily driven by a stored procedure. This process aims to streamline inventory movement between locations based on predefined rules, ensuring efficiency, proper packaging, and comprehensive traceability.

## 1. Purpose
The primary purpose of this automated process is to:
* Automatically identify and allocate inventory for transfers between specified locations.
* Group transfer requirements efficiently into single transfer documents (Transfer Headers).
* Optimise physical packing by assigning transfer lines to cartons based on a defined capacity.
* Ensure full traceability from the initial allocation parameters to the final transfer records.
* Provide robust error handling and auditing for all operations.

## 2. Key Entities Involved
| Table Name                | Description                                                                                     |
|---------------------------|-------------------------------------------------------------------------------------------------|
| dbo.TransferParameter     | Defines the rules for what, where, and when to transfer (e.g., Min/Max quantities, lead times, source/destination locations, items). |
| dbo.StockLocations        | Provides current inventory levels (quantity on hand) at various locations.                      |
| dbo.TransferAllocationRule| Contains specific rules for calculating transfer quantities (e.g., transfer ratios).            |
| dbo.TransferHeader        | The main document representing a planned inventory transfer.                                    |
| dbo.TransferLine          | Details the specific items and quantities requested within a TransferHeader.                    |
| dbo.Carton                | Represents a physical carton used for packing items within a transfer.                          |
| dbo.Manifest              | The shipping manifest associated with a TransferHeader.                                         |
| dbo.ManifestCarton        | A junction table linking manifests to cartons.                                                  |
| dbo.TransferHeaderParameter| A junction table for traceability, linking a TransferHeader to all TransferParameter records that contributed to its creation. |
| dbo.AuditLog              | Records detailed information about the execution status (success, failure, skipped operations) of the allocation process. |

## 3. Allocation Process Flow (zusp_auto_allocate_transfers_in_revise_6)
The zusp_auto_allocate_transfers_in_revise_6 stored procedure executes the following steps:

* Select Active Parameters: Retrieves all active TransferParameter rules that are currently effective.
* Group Parameters: This function identifies unique combinations of SourceLocationID, DestinationLocationID, and LeadTime from the active parameters. Each unique group will create a single TransferHeader.
* Calculate Transfer Quantities: For each item within a grouped parameter set:
* It queries dbo.StockLocations for QuantityOnhand.
* Applies the TransferRatio from dbo.TransferAllocationRule.
* Adjusts the calculated quantity based on MinQuantity and MaxQuantity specified in the TransferParameter.
* If the calculated quantity is greater than zero, a temporary table (@TransferLines) with items and their requested quantities is created.
#### Conditional Transfer Document Creation:
* Crucially, a TransferHeader and its corresponding Manifest are ONLY created if the @TransferLines temporary table contains at least one item. This prevents the creation of empty or unnecessary transfer documents.
* If no eligible items are found for a group, an entry is logged in dbo.AuditLog indicates that the group was skipped.
#### Traceability Linkage:
* Once a TransferHeader is created, entries are inserted into the dbo.TransferHeaderParameter junction table. This links the newly created * * TransferHeaderID to every TransferParameterID that belonged to the Source/Destination/LeadTime group from which the header was derived, ensuring full traceability.
#### Intelligent Carton Packing:
* As TransferLine records are processed from the @TransferLines temporary table, they are assigned to Cartons.
* A new Carton record is created every time the number of lines processed reaches the defined @CartonCapacity (e.g., 8 lines per carton).
* Each Carton is linked to the TransferHeader and the Manifest via dbo.ManifestCarton.
* Finalising Transfer Lines: Each TransferLine is inserted, linking it to the TransferHeader and its assigned Carton.
Transaction Management: The entire process runs within a database transaction. If an error occurs, the transaction is rolled back, ensuring data integrity.
#### Auditing:
* Success: Upon successfully completing the entire procedure, a detailed success log is written to dbo.AuditLog.
* Failure: In case of any runtime error, the transaction is rolled back, and a comprehensive error log (including the error message) is inserted into the dbo.AuditLog.
* Skipped Groups: As mentioned in step 4, groups for which no transfer lines could be generated are also logged.

### 4. Comprehensive Data Model to Support Allocation Process
``` mermaid
erDiagram
    TransferParameter {
        int TransferParameterID PK
        int ItemID FK
        int SourceLocationID
        int DestinationLocationID
        decimal MinQuantity
        decimal MaxQuantity
        int LeadTime
        int TransferAllocationRuleID FK
        boolean IsActive
        datetime EffectiveFromDate
        datetime EffectiveToDate
    }

    StockLocations {
        int ItemID PK,FK
        int LocationID PK,FK
        decimal QuantityOnhand
    }

    TransferAllocationRule {
        int TransferAllocationRuleID PK
        decimal TransferRatio
    }

    TransferHeader {
        int TransferHeaderID PK
        int SourceLocationID FK
        int ReceivingLocationID FK
        datetime ExpectedReceiptDate
        int TransferStatusID
        datetime CreatedDate
        string CreatedBy
    }

    TransferHeaderParameter {
        int TransferHeaderParameterID PK
        int TransferHeaderID FK
        int TransferParameterID FK
        datetime CreatedDate
        string CreatedBy
    }

    Manifest {
        int ManifestID PK
        int TransferHeaderID FK
        datetime CreatedDate
        string CreatedBy
    }

    Carton {
        int CartonID PK
        int TransferHeaderID FK
        datetime CreatedDate
        string CreatedBy
    }

    ManifestCarton {
        int ManifestID PK,FK
        int CartonID PK,FK
    }

    TransferLine {
        int TransferLineID PK
        int TransferHeaderID FK
        int ItemID FK
        decimal QtyRequested
        datetime CreatedDate
        string CreatedBy
        int CartonID FK
    }

    AuditLog {
        string Action
        string ActionDescription
        string ActionType
        string EntityName
        string EventType
        datetime CreatedDate
        string Details
        string CreatedBy
        string Module
        boolean Success
        string Message
    }

    TransferParameter ||--o{ StockLocations : "references"
    TransferParameter ||--o{ TransferAllocationRule : "references"

    TransferHeader ||--o{ TransferHeaderParameter : "linked to"
    TransferParameter ||--o{ TransferHeaderParameter : "linked to"

    TransferHeader ||--|{ Manifest : "has 1"
    TransferHeader ||--o{ Carton : "has many"
    TransferHeader ||--o{ TransferLine : "has many"
    Manifest ||--o{ ManifestCarton : "includes"
    Carton ||--o{ ManifestCarton : "is included in"
    Carton ||--o{ TransferLine : "contains many"

    %% AuditLog is a separate logging entity, not directly part of the core transfer flow relationships
```