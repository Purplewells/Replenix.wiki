# Post Distribution - Concept Overview

## What is Post Distribution?

**Post Distribution** refers to the **allocation or redistribution of inventory *after* the initial distribution round**. This is common in dynamic inventory systems where demand fluctuates and locations may raise additional requests for stock.

## Use in the Stored Procedure

In the stored procedure  
`[dbo].[zusp_ops_allocations_p0_ProcessPostDistributionAllocations_indev]`, **Post Distribution**:

- Handles `PostDistributionRequest` records where `RequestStatusID = 1` (pending).
- Redistributes inventory from available source locations (e.g., warehouses or other stores) based on:
  - **Transfer allocation rules**
  - **Minimum and maximum allocation constraints**
  - **Inventory availability at source**
  - **Transfer type logic** (DC → Store, Store → Store, etc.)
- Updates inventory and transaction logs
- Changes the request status to "Allocated"

## Real-World Analogy

1. A Central Distribution Centre (DC) sends 100 units of Product A to 10 stores.
2. After a week, Store #3 realises it underestimated demand and now needs 30 more units.
3. Store #3 submits a **Post Distribution Request** for 30 units.
4. The system:
   - Checks other stores or DCs for available stock.
   - Uses **Transfer Allocation Rules** to determine how to split and assign the 30 units.
   - Adjusts inventory, creates transfer records, and updates the request status.

## Working Example

### Scenario

- **ItemID**: 101 (Product A)
- **Total Requested (Post Distribution)**: 100 units
- **Transfer Allocation Rules** for Item 101:
  
| LocationID | TransferRatio (%) | MinQty | MaxQty |
|------------|-------------------|--------|--------|
| 201 (Store A) | 40                | 20     | 50     |
| 202 (Store B) | 30                | 15     | 30     |
| 203 (Store C) | 30                | 10     | 40     |


### Step-by-Step Allocation

#### 1. **Initial Ratio-Based Allocation**

- Store A: `100 * 40% = 40`
- Store B: `100 * 30% = 30`
- Store C: `100 * 30% = 30`

#### 2. **Apply Min/Max Constraints**

- Store A: 40 → Valid (between 20 and 50)
- Store B: 30 → Valid (between 15 and 30)
- Store C: 30 → Valid (between 10 and 40)

**Allocated Total = 100**  
**Remaining = 0 → No redistribution needed**

### If Constraint Was Violated

Suppose Store B had `MaxQty = 20`. Allocation changes:

- Store B: 30 → **Reduced to 20**
- New allocated total = 40 (A) + 20 (B) + 30 (C) = 90
- **Remaining = 10**

#### 3. **Redistribution of Remaining (10)**

Eligible locations (A and C) with available "room":

- Store A: Max 50 – 40 = 10
- Store C: Max 40 – 30 = 10

Order by RoomForMore:
- Store A → gets 5
- Store C → gets 5

Final Allocation:

| Location | AllocatedQty |
|----------|--------------|
| Store A  | 45           |
| Store B  | 20           |
| Store C  | 35           |
| **Total**| **100**      |

## Summary

- **Post Distribution** addresses needs after primary distribution.
- Ensures fairness using **Transfer Ratios** and constraints.
- System redistributes leftover quantities automatically.
- Protects source inventory from overdrawing with `QuantityOnHand >= AllocatedQty` logic.
- Provides auditability and traceability via logs and transfer transactions.

## 👨‍🎤 Post Distribution Process Data Flow 

``` mermaid
flowchart TD
    A[Start: Post Distribution Request Received] --> B{RequestStatusID = 1?}
    B -- No --> Z[Exit: No Action]
    B -- Yes --> C[Fetch Eligible Transfer Allocation Rules]
    C --> D[Calculate Initial Allocations Based on Transfer Ratios]
    D --> E[Apply Min/Max Constraints per Rule]

    E --> F{Remaining Qty to Allocate?}
    F -- No --> G[Finalize Allocations]
    F -- Yes --> H[Redistribute Remaining Qty Based on RoomForMore]

    H --> G
    G --> I[Update Allocations Table]
    I --> J[Log Transactions]
    J --> K[Update PostDistributionRequest Status to Allocated]
    K --> L[End]
```
