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