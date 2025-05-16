The Product Lifecycle Management (PLM) process controls how products are introduced, maintained, transitioned, and retired across the merchandise ecosystem. This lifecycle view ensures accurate planning, pricing, replenishment, and forecasting throughout each stage of a product’s life.

### 🧑‍🏫 1. Product Introduction (New Product Setup)
Steps:
* Item created in the Item Master (with attributes like brand, category, vendor).
* Assigned a lifecycle phase: New.

### Forecasting seeded using:

* Analogue products (historically similar items).
* Attribute-based logic (category, size, brand).
* Pricing strategies and the initial cost set.
* Supplier, vendor, and unit configurations defined.
* Promotion planning and markdown placeholders are optionally scheduled.

### 👨‍🎤 2. Active/Live Phase (In-Stock Management)
**Steps:**

* Item is now purchasable and stocked.
* Replenishment rules apply.
* Demand forecast is refined with real sales data.
* Price Events or Cost Changes can drive price adjustments.
* Sales velocity monitored.
* Included in markdown and promotional evaluations.
* Performance is tracked against KPIs.

### 🤞3. Transition Phase (Product Substitution or Supersession)
**Steps:**

* If a product is to be replaced:
* A successor product is linked.
* A transition curve is configured to transfer demand.
* Old item begins demand fade.
* Replacement product begins ramp-up forecasting.
* Inventory balancing and transfer logic may apply.

### 🤗 4. Markdown & Clearance Phase
**Steps:**

* Product enters decline/phase-out.
* Price markdown events are scheduled based on lifecycle rules.
* Clearance activities triggered.
* Inventory burn-down strategy applied.
* The product may be moved to an outlet, online clearance, or bulk sale channels.

### 🙌 5. Discontinuation (Obsolete Phase)
**Steps:**

* Product marked as Discontinued.
* Final inventory disposition handled (write-offs, liquidation).
* Historical performance archived.
* SKU is closed to PO creation and is no longer visible to downstream systems for planning.

## 🫎 Product Lifecycle in Replenix
```mermaid
sequenceDiagram
    autonumber
    participant Planner
    participant ProductCatalog
    participant ForecastEngine
    participant Replenishment
    participant PricingEngine
    participant PromotionMgr
    participant InventoryMgr

    %% Phase 1: New Product Setup
    Planner->>ProductCatalog: Create New Item (with attributes)
    ProductCatalog->>ForecastEngine: Seed forecast using analogues or attributes
    ForecastEngine-->>ProductCatalog: Initial forecast generated
    Planner->>PricingEngine: Set Initial Cost & Retail Price
    Planner->>PromotionMgr: Schedule Introductory Promotion (optional)

    %% Phase 2: Active Life
    Note over ProductCatalog, ForecastEngine: Item is now Active
    ForecastEngine->>ForecastEngine: Refine forecast based on sales
    Replenishment->>InventoryMgr: Reorder based on demand
    PricingEngine->>PricingEngine: Monitor for price changes
    PromotionMgr->>PricingEngine: Trigger price events (if applicable)

    %% Phase 3: Transition
    Planner->>ProductCatalog: Assign Successor Item (if any)
    ForecastEngine->>ForecastEngine: Transfer demand using transition curve
    Replenishment->>InventoryMgr: Reduce orders for old item, increase for new

    %% Phase 4: Markdown & Clearance
    Planner->>PricingEngine: Initiate Markdown
    PricingEngine->>InventoryMgr: Apply clearance price
    InventoryMgr->>InventoryMgr: Burn-down remaining stock

    %% Phase 5: Discontinuation
    Planner->>ProductCatalog: Mark Item as Discontinued
    InventoryMgr->>InventoryMgr: Final inventory disposition
    ProductCatalog-->>All: SKU delisted from active systems
```

## 🦒Product Lifecycle States

```mermaid
flowchart TD
    A[New Product Setup] --> B[Active Product Lifecycle]
    B --> C[Transition Successor Assigned?]
    C -->|Yes| D[Transition Forecast & Inventory]
    C -->|No| E[Standard Lifecycle Decline]
    D --> F[Markdown & Clearance]
    E --> F
    F --> G[Discontinuation & Delisting]

    %% Comments
    A:::new
    B:::active
    C:::transition
    D:::transition
    E:::decline
    F:::markdown
    G:::discontinued

    classDef new fill:#b4f8c8,stroke:#2d6a4f,stroke-width:2px;
    classDef active fill:#a0c4ff,stroke:#023e8a,stroke-width:2px;
    classDef transition fill:#ffd6a5,stroke:#fb8500,stroke-width:2px;
    classDef decline fill:#ffadad,stroke:#d00000,stroke-width:2px;
    classDef markdown fill:#ffdd99,stroke:#ff8800,stroke-width:2px;
    classDef discontinued fill:#d3d3d3,stroke:#666666,stroke-width:2px;
```
* The sequence diagram shows actors interacting during each lifecycle phase.
* The flowchart shows the state progression of an item across its lifecycle.

### 🔌 Integration Points

| Integration Area         | System(s) Involved            | Purpose                                                         | Data Exchanged                                                  | Frequency            |
|--------------------------|-------------------------------|------------------------------------------------------------------|------------------------------------------------------------------|----------------------|
| Item Master Sync         | ERP, eCommerce, POS           | Synchronize item creation and updates across platforms           | Item codes, descriptions, hierarchy, status                     | Real-time / Batch    |
| Vendor Master            | ERP, Supplier Network         | Maintain updated vendor information for purchasing               | Vendor codes, contact info, payment terms                       | Batch                |
| Purchase Orders          | ERP, WMS                      | Automate PO creation and status tracking                         | PO headers, lines, quantities, dates                            | Real-time / Batch    |
| Inventory Updates        | WMS, Store Ops                | Reflect inventory movements and stock on hand                    | SKU-level inventory, adjustments, receipts                      | Real-time            |
| Price & Cost Updates     | POS, ERP, eCommerce           | Push cost/price changes to all selling channels                  | Cost price, retail price, markdowns                            | Real-time / Scheduled|
| Promotion Broadcast      | POS, eCommerce, Digital Signage| Apply and communicate promotions across channels                | Promo codes, item lists, date ranges, discount details          | Scheduled            |
| Sales Data Ingestion     | POS, eCommerce                | Feed actual sales data for demand planning & replenishment       | SKU, store, quantity, timestamp                                | Real-time / Batch    |
| Demand Forecast Export   | Forecast Engine               | Export forecasted demand for procurement planning                | SKU, location, date, projected units                            | Scheduled            |
| Replenishment Orders     | ERP, WMS                      | Create orders for stock replenishment based on rules             | SKU, location, order qty, vendor                                | Scheduled            |
| Markdown Lifecycle Feed  | Pricing Engine, ERP           | Coordinate markdown strategies with cost impact                  | Markdown rules, effective dates, affected SKUs                  | Scheduled            |
| Master Data Publishing   | MDM, External APIs            | Expose harmonized master data externally                         | SKU, vendor, price zone, attributes                             | Batch                |
| Alerts & Notifications   | Email, SMS Gateway, Dashboard | Notify users on events like price conflicts, inventory thresholds| Event type, user, action required                               | Real-time            |
