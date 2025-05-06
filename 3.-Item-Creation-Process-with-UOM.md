Let’s walk through a typical item creation process and highlight how the Unit of Measure (UOM) is applied during this process.

## 🏗️ Item Creation Process with UOM — Walkthrough

Let’s say you’re setting up a new product:  
🧴 “Lavender Body Wash 500ml”

---

### 🪜 Step-by-Step: Item Creation Flow

### 1. Create Base Item Record

🗂️ **Table**: `Item` (or `ProductMaster`)

| Field        | Example Value             |
|--------------|---------------------------|
| ItemID       | 1005                      |
| ItemName     | Lavender Body Wash 500ml  |
| ItemCategory | Personal Care > Body Wash |
| Brand        | FreshGlow                 |
| BaseUOM      | EACH                      |
| Status       | Active                    |

→ **BaseUOM** is the primary inventory unit — in this case, EACH bottle.

---

### 2. Define Associated UOMs

🗂️ **Table**: `Item_UOM` (ItemUnitOfMeasure)

| ItemUOMID | ItemID | UOM   | UOMType  | ConversionFactor | DefaultForType |
|-----------|--------|-------|----------|------------------|----------------|
| 1         | 1005   | EACH  | Base     | 1                | Yes            |
| 2         | 1005   | CASE  | Purchase | 12               | Yes            |
| 3         | 1005   | EACH  | Sales    | 1                | Yes            |
| 4         | 1005   | DOZEN | Stocking | 12               | No             |

💡 **DefaultForType** tells the system which UOM to default in transactions.

---

### 3. (Optional) Define Pricing by UOM

🗂️ **Table**: `Item_Pricing` or `Vendor_Catalog`

| ItemID | UOM  | Price | Currency |
|--------|------|-------|----------|
| 1005   | CASE | 60.00 | USD      |
| 1005   | EACH | 5.99  | USD      |

- **CASE** is used when ordering from vendor.  
- **EACH** is used when selling to customers.

---

### 4. (Optional) Define Packaging Information

🗂️ **Table**: `Item_Packaging` or `ItemDimensions`

| ItemID | UOM  | Height | Width | Depth | Weight |
|--------|------|--------|-------|-------|--------|
| 1005   | EACH | 20cm   | 8cm   | 5cm   | 0.6kg  |
| 1005   | CASE | 25cm   | 30cm  | 40cm  | 8.0kg  |

Used in logistics and warehouse planning.

---

## 🔄 How UOM Enables Multi-Channel Transactions

| Channel        | UOM Used | Action                       |
|----------------|----------|------------------------------|
| Procurement    | CASE     | Ordered from vendor in CASES |
| Inventory      | EACH     | Stored and counted in EACH   |
| Sales (Retail) | EACH     | Sold individually            |
| Reports        | EACH     | Normalized reporting         |

---

## 🧠 Summary

- UOM is assigned during item creation in the `Item_UOM` table.  
- One item may have multiple UOMs with defined roles (base, purchase, sales).  
- Conversions and defaults enable seamless multi-channel and multi-system interactions.

Would you like an example of how this item flows through the system — from purchase to warehouse to sale — using these UOMs?
