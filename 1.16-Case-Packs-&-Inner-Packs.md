
1.  **Item Packaging (or "Each")**: This is the smallest, primary unit of packaging for a product that a consumer typically buys.
    *   Example: A single candy bar wrapper, a single can of soda, a single bottle of shampoo.

2.  **Inner Pack (or "Retail Pack," "Consumer Pack")**: This is an intermediate level of packaging that groups multiple "eaches" together. Inner packs are often designed for retail display or sold as a multi-unit pack to consumers. They are not always present; it depends on the product and how it's sold.
    *   Example: A six-pack of soda cans (where each can is an "each"), a display box holding 12 candy bars, and a shrink-wrapped bundle of three bottles of shampoo.

3.  **Case Pack (or "Shipper," "Outer Case," "Master Case")**: This is the largest of the three, a shipping container (usually a corrugated cardboard box) that holds multiple inner packs or, if there are no inner packs, multiple "eaches." Case packs are primarily for transit, warehousing, and handling by businesses in the supply chain (manufacturers, distributors, retailers).
    *   Example: A cardboard box containing four 6-packs of soda (totalling 24 cans), a box containing 10 display boxes of candy bars (totalling 120 candy bars), or a box directly containing 48 unwrapped bars of soap (if the soap bars are sold individually and don't have inner packs).

**In summary, the hierarchy is typically:**

*   **Item Packaging (Each)** -> **Inner Pack** (optional) -> **Case Pack**

Think of it like this:

*   You buy an **item** (e.g., one can of soup).
*   Sometimes, that item is sold as part of an **inner pack** (e.g., a shrink-wrapped pack of 4 cans of soup).
*   The store receives those inner packs (or individual items if there are no inner packs) in a **case pack** (e.g., a large box containing 6 of those 4-can inner packs for 24 cans of soup).

Each level of this packaging hierarchy often has its own unique identifier (like a GTIN—Global Trade Item Number) for tracking and inventory management throughout the supply chain.

## Data Model Representation
```mermaid
erDiagram
    Item {
        string item_id PK "Primary Key"
        string name
        string description
        string sku
        string upc_ean
        float length
        float width
        float height
        string dimensions_unit
        float weight
        string weight_unit
    }
    InnerPack {
        string inner_pack_id PK "Primary Key"
        string name
        string description
        string sku
        string upc_ean_inner
        int quantity_per_inner_pack
        float length
        float width
        float height
        string dimensions_unit
        float weight
        string weight_unit
    }
    CasePack {
        string case_pack_id PK "Primary Key"
        string name
        string description
        string sku
        string gtin
        enum contains_entity_type "InnerPack|ProductItem"
        string contains_entity_id
        int quantity_of_contained_entities
        float length
        float width
        float height
        string dimensions_unit
        float weight
        string weight_unit
    }

    InnerPack ||--o{ Item : "contains"
    CasePack ||--o{ InnerPack : "may contain"
    CasePack ||--o{ Item : "may contain"

```