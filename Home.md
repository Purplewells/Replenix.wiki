# Welcome to the Replenix wiki!
The product management process at Replenix follows an AGILE development lifecycle (SDLC) tailored to the unique needs of merchandising, supply chain, and product retail planning. While internal specifics can vary across product lines (e.g., Demand Planning, Warehouse Management, Pricing), the general product management process flow in Replenix includes these core stages:

## 🛒Product Management Lifecycle

The Product Management Lifecycle (PML) refers to a structured approach that allows businesses, especially those in retail, CPG, and distribution, to manage a product's entire lifespan from introduction to discontinuation while ensuring accurate demand forecasts and inventory alignment.

The Replenix solution intends to leverage AI, machine learning, and microservices to optimise forecast accuracy and inventory levels. The product management process encompasses the following core functionalities:

### Core Functions and Capabilities

| Capability                       | Description |
|----------------------------------|-------------|
| **Product Introduction Planning**    | Helps plan and model demand for new products using similar existing products, **attributes**, and **LFL comparisons**. |
| **Lifecycle Phase Management**    | Manages product lifecycle phases (e.g., New, Active, Mature, Declining, Obsolete), with associated forecasting strategies for each stage. |
| **Transition Management**         | Supports **product substitution and supersession** scenarios, helping migrate demand from an old product to its replacement. |
| **Attribute-Based Forecasting**   | Uses product attributes (e.g., brand, category, price point) to generate forecasts when history is unavailable or unreliable. |
| **Discontinuation Planning**      | Smooth phase-out with **demand fade curves**, ensuring leftover stock is minimized and promotions are aligned. |
| **Hierarchical Forecasting**      | Works across product hierarchies—SKU, brand, category, or region—for more granular or aggregated insights. |
| **Simulation & Scenario Analysis**| Allows planners to simulate the impact of product introductions or exits on demand and inventory. |
| **Collaboration Support**         | Integrated workflows for planners, merchandisers, and supply chain managers to collaborate on product changes. |

## System Interaction
This sequence diagram shows how different parts of a system interact over time, step by step, in the order events occur. It addresses "Who talks to whom, and in what order". It is part of UML (Unified Modelling Language) and is widely used in system design, business analysis, and software architecture.
This aligns with processes from enterprise retail systems and supports scalable item lifecycle management.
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

