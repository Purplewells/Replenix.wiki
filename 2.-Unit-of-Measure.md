
In Replenix Portfolio Merchandise Management (RPMM), the Unit of Measure (UOM) is crucial in purchasing, stocking, selling, and reporting items. As a consultant, understanding its application is key to advising on inventory accuracy, pricing consistency, and operational efficiency. Here's how UOM is typically applied to an item:

# 🛒Primary Use of Unit of Measure (UOM)
Each item in RPMM has at least one default or “base” Unit of Measure — the smallest logical unit in which it is tracked (e.g., Each, Box, Kilogram, Litre, Meter).

## Types of Units of Measure for an Item
| UOM Type      | Description                                                            | Example                        |
| ------------- | ---------------------------------------------------------------------- | ------------------------------ |
| Base UOM      | Standard tracking unit for inventory.                                  | "Each" for a bottle of shampoo |
| Purchase UOM  | The unit in which an item is ordered from the supplier.                | "Case" = 12 Each               |
| Stocking UOM  | The unit used internally to store/count inventory. Often the same as the base. | "Each" or "Box"        |
| Sales UOM     | The unit in which an item is sold.                                     | "Each", "Pair", or "Kg"        |
| Reporting UOM | Used for analytics (e.g., standardising different units).              | All UOMS normalised to "Each"  |


## 3. UOM Conversion Mapping
If an item can be purchased in one UOM and sold in another, a UOM conversion is required. This usually includes:
```
Item: Shampoo
Item ID
From UOM → To UOM
Conversion factor (e.g., 1 Case = 12 Each)
```
## 4. UOM in the Data Model
A typical data model might include:
```
- Item table: Stores Base UOM
- UOM table: List of all valid UOMs
- ItemUnitOfMeasurement table: Maps UOMs to items with conversion factors and UOM type
```
| ItemID | BaseUOM | Description      |
|--------|---------|------------------|
| 1001   | EACH    | 250ml Shampoo    |

| ItemUOMID | ItemID | UOM  | UOMType  | ConversionFactor |
|-----------|--------|------|----------|------------------|
| 1         | 1001   | EACH | Base     | 1                |
| 2         | 1001   | CASE | Purchase | 12               |
| 3         | 1001   | EACH | Sales    | 1                |

```
### Why It Matters
- This approach is needed to prevent inventory mismatches (e.g., receiving 2 cases and counting them as 2 items instead of 24).
- Ensures pricing is correct per UOM (e.g., $30 per case ≠ $30 per unit).
- Affects replenishment, cost calculations, and reporting accuracy.

```
                 +---------------------+
                 |      ITEM           |
                 |---------------------|
                 | ItemID: 1001        |
                 | Name: Shampoo 250ml |
                 | BaseUOM: EACH       |
                 +---------------------+
                           |
                           | 1 : Many
                           v
             +-----------------------------+
             |        ITEM_UOM             |
             |-----------------------------|
             | ItemUOMID: 1                |
             | ItemID: 1001                |
             | UOM: EACH                   |
             | UOMType: Base               |
             | ConversionFactor: 1         |
             +-----------------------------+
             | ItemUOMID: 2                |
             | ItemID: 1001                |
             | UOM: CASE                   |
             | UOMType: Purchase           |
             | ConversionFactor: 12        |
             +-----------------------------+
             | ItemUOMID: 3                |
             | ItemID: 1001                |
             | UOM: EACH                   |
             | UOMType: Sales              |
             | ConversionFactor: 1         |
             +-----------------------------+
                           |
                           | Many : 1
                           v
             +----------------------+
             |        UOM           |
             |----------------------|
             | UOMCode: EACH        |
             | Description: Each    |
             +----------------------+
             | UOMCode: CASE        |
             | Description: Case of |
             | 12 shampoo bottles   |
             +----------------------+
```
The Interpretation is that:
- The ITEM table holds the product with a base UOM.
- The ITEM_UOM table allows you to map multiple UOMs (sales, purchase, etc.) to that item, along with the conversion factor.
- The UOM table is a dictionary or lookup table that holds descriptions for each UOM
```
```
The Unit of Measure (UOM) is most relevantly maintained at the Item level — specifically in an associated table often called something like ItemUnitOfMeasure.

```
#### This is where UOMs are associated with a specific item, including:
- The type of UOM (Base, Purchase, Sales, etc.)
- The conversion factor between UOMs
- Whether it's active or preferred for certain transactions
