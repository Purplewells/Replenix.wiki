# Welcome to the Replenix wiki!
This flowchart aligns with processes from enterprise retail systems and supports scalable item lifecycle management.
```mermaid
sequenceDiagram
    participant Merchandiser
    participant ItemService
    participant TaxService
    participant PriceService
    participant ComplianceService
    participant ApprovalWorkflow
    participant ERP/WMS/POS

    Merchandiser->>ItemService: Propose New Item
    ItemService->>ItemService: Generate SKU & Create Master Record
    ItemService->>ItemService: Assign Category, Brand, Vendor
    ItemService->>TaxService: Apply Tax Rules
    TaxService-->>ItemService: Tax Rule Assignment Complete
    ItemService->>PriceService: Set Retail Price, Cost
    PriceService-->>ItemService: Price Config Saved
    ItemService->>ComplianceService: Add Waste Code, Shrink Rate
    ComplianceService-->>ItemService: Compliance Info Validated
    ItemService->>ApprovalWorkflow: Submit for Approval
    ApprovalWorkflow-->>ItemService: Approved
    ItemService->>ERP/WMS/POS: Distribute Item Details
    ERP/WMS/POS-->>ItemService: Distribution Confirmed
    loop Lifecycle Management
        Merchandiser->>ItemService: Update Price/Cost/Tax
        ItemService->>PriceService: Process Price Event
        ItemService->>TaxService: Update Tax Logic
        ItemService->>ApprovalWorkflow: Resubmit if Needed
    end
    Merchandiser->>ItemService: Deactivate or Archive Item
```

### 🔍 Item Creation & Curation Process – Role Descriptions

| **Actor / Service**     | **Description**                                                                 |
|-------------------------|----------------------------------------------------------------------------------|
| **Merchandiser**        | Initiates item setup and oversees lifecycle updates.                            |
| **ItemService**         | Central service handling item master data creation, categorization, and updates.|
| **TaxService**          | Applies and validates tax logic based on item category, vendor, or region.      |
| **Price Service**        | Manages pricing setup including retail price, cost, and price events.           |
| **Compliance Service**   | Validates compliance attributes like Waste Code, Shrink Rate, etc.              |
| **Approval Workflow**    | Controls item state transitions like draft → approved → active.                 |
| **ERP / WMS / POS**     | External systems consuming item data after approval for operations.             |

