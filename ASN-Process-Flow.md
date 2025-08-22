This shows how ASN acts as a pre-receipt notice, allowing warehouse or ERP system to be ready before the shipment physically arrives
```mermaid
flowchart LR
    PO[Purchase Order] --> Vendor[Vendor/Supplier]
    Vendor --> ASN[Advanced Shipping Notice]
    ASN --> ERP[ERP / Warehouse System]
    Vendor --> Shipment[Goods Shipped]
    Shipment --> GRN[Goods Receipt / GRN]
    ERP --> GRN
    GRN --> Inventory[Update Inventory]
```
### Explanation:

* PO → Vendor: You place a purchase order.
* Vendor → ASN → ERP: Vendor sends an ASN before shipment. The ERP system receives it and can pre-stage expected goods.
* Vendor → Shipment → GRN: Physical goods are shipped and then received at the warehouse.
* ERP → GRN → Inventory: Goods Receipt (GRN) is posted in the system, updating stock and confirming quantities.

This Mermaid diagram shows integrating PO lines, GRN lines, policy checks, and ASN
```mermaid
flowchart TD
    subgraph Procurement
        PO[Purchase Order]
        PO --> PO_Details[PO Line Items]
    end

    subgraph Vendor
        ASN[Advanced Shipping Notice]
        Shipment[Goods Shipped]
    end

    subgraph Warehouse/ERP
        GRN[Goods Receipt Note]
        GRN_Details[GRN Line Items]
        PolicyCheck[Policy/Tolerance Check]
        Inventory[Update Inventory]
        Alerts[Dashboard / Alerts]
    end

    PO_Details --> Vendor
    Vendor --> ASN
    ASN --> GRN
    Shipment --> GRN

    GRN --> GRN_Details
    GRN_Details --> PolicyCheck
    PolicyCheck --> Inventory
    PolicyCheck --> Alerts

    style Procurement fill:#f9f,stroke:#333,stroke-width:1px
    style Vendor fill:#bbf,stroke:#333,stroke-width:1px
    style Warehouse/ERP fill:#bfb,stroke:#333,stroke-width:1px

```
### Explanation of flow:
* PO → PO Line Items: The purchase order has detailed line items with quantities and prices.
* Vendor → ASN: Vendor sends an ASN per line item before goods are shipped.
* Goods Shipped → GRN: Physical shipment arrives, creating the Goods Receipt Note.
* GRN → GRN Line Items → Policy Check: Each received line is validated automatically against tolerance policy (quantity/price).
* Policy Check → Inventory / Alerts: Approved lines update inventory; mismatches trigger alerts for action.
This model allows you to pre-validate receipts using ASNs, auto-check policies, and alert for discrepancies before affecting stock or accounting.