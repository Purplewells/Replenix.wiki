Here’s a step-by-step walkthrough of using Unit of Measure (UOM) during everyday transactions — specifically Purchase Orders and Stock Counts — and how it's handled via the `ItemUnitOfMeasure` layer.

## 🛒 1. Purchase Order (PO) Transaction Flow

### Scenario:
Let’s say you’re ordering Shampoo (`ItemID: 1001`), and the supplier sells it in **CASES** (12 bottles per case).

### Step-by-Step:

1. ✅ User selects ItemID 1001 in the PO screen.
2. 📦 The system pulls available UOMs from the `ItemUnitOfMeasure` table (e.g., EACH, CASE).
3. 🧾 User selects “CASE” as the UOM for the PO line.
4. 🧮 System uses the conversion factor from `ItemUnitOfMeasure` to calculate:
   - Ordered Quantity in CASE = 10  
   - Internal Quantity in EACH = 10 CASE × 12 = 120 EACH
5. 💰 Price per CASE is fetched (e.g., $30 per CASE) — stored in supplier catalog or pricing table.
6. 🗳️ The PO line stores both the ordered UOM (CASE) and the base quantity (EACH) for inventory tracking.
7. 📥 Upon receipt:
   - The receiving system converts 10 CASE into 120 EACH.
   - Inventory increases by 120 EACH in the stock table.
   - The transaction log reflects the UOM used and conversion.

## 🧮 2. Stock Count (Cycle Count or Full Inventory)

### Scenario:
Warehouse staff performs a physical count of Shampoo bottles.

### Step-by-Step:

1. 📋 System prepares count sheet with base UOM — usually EACH.
2. 🧍 Staff counts 5 CASES on a pallet and 6 loose bottles.
3. 🧮 User enters 5 CASE + 6 EACH
4. 🔁 System:
   - Converts 5 CASE × 12 = 60 EACH  
   - Adds 6 loose EACH  
   - Total counted = 66 EACH
5. ✅ System compares counted quantity (66 EACH) to recorded inventory in base UOM (e.g., 72 EACH).
6. 📉 Discrepancy of -6 EACH triggers an adjustment.
7. 🧾 Adjustment transaction is logged in base UOM (EACH), including reference to original UOMs counted for audit.

## 🔄 Why This Matters

| Aspect             | Why UOM is Essential                                       |
|--------------------|------------------------------------------------------------|
| Purchase Accuracy  | Supplier sells in CASE, but internal system tracks in EACH |
| Cost Calculations  | Accurate per-unit cost derived via conversion              |
| Stock Management   | Prevents over- or under-stocking                           |
| Reporting Consistency | Normalised UOM ensures clear comparisons              |
| Audit & Compliance | Transaction logs track original UOMs used                  |


