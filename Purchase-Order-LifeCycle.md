# Overview
The Purchase Order process is a core function of Replenix that allows internal users to request, approve, order, receive, and pay for goods or services from registered vendors. This workflow ensures that procurement is controlled, auditable, and efficient.
## 🙉Roles Involved
- Requester – Initiates the purchase requisition.
- Procurement Officer – Reviews requests and creates purchase orders.
- Approval Manager – Approves or rejects POs.
- Vendor – Receives the PO and delivers goods.
- Merchandiser – Confirms goods delivery and quality.
- Finance – Handles payment processing.
- Inventory – Updates stock records after goods receipt.

```mermaid
sequenceDiagram
    autonumber

    participant Planner
    participant Buyer
    participant System
    participant Supplier
    participant Warehouse
    participant Finance

    %% PO Creation (Automated or Manual)
    Planner->>System: 🛠️ Triggers Replenishment / Forecast Run
    System->>System: ⚙️ Generates PO (Automated)
    Buyer->>System: 🛠️ Optionally Creates PO Manually

    %% PO Approval
    System->>Buyer: ⚙️ Sends PO for Approval (Workflow)
    Buyer->>System: 🛠️ Reviews & Approves PO
    System->>System: ⚙️ Updates PO Status = 'Approved'

    %% PO Transmission
    System->>Supplier: ⚙️ Sends PO via EDI/XML
    Supplier->>System: ⚙️ Acknowledges PO Receipt

    %% Shipment and Receiving
    Supplier->>Warehouse: ⚙️ Ships Goods
    Warehouse->>System: 🛠️ Scans and Receives Goods
    System->>System: ⚙️ Updates PO Details (Qty, Status)

    %% Invoicing and 3-Way Matching
    Supplier->>Finance: ⚙️ Sends Invoice
    Finance->>System: 🛠️ Enters/Imports Invoice
    System->>System: ⚙️ Performs 3-Way Match (PO vs GRN vs Invoice)
    alt Match Successful
        System->>Finance: ⚙️ Marks Invoice Ready for Payment
    else Match Fails
        System->>Buyer: ⚙️ Flags Exception
        Buyer->>System: 🛠️ Reviews and Resolves
    end

    %% PO Closure
    System->>System: ⚙️ Auto-closes PO if Fulfilled
    System->>Buyer: ⚙️ Notifies PO Closed

    %% PO Return (Variation)
    Warehouse->>System: 🛠️ Initiates Return to Vendor (RTV)
    System->>Supplier: ⚙️ Notifies Supplier of Return
    System->>System: ⚙️ Adjusts Inventory and PO Record

    %% PO Cancellation (Variation)
    Buyer->>System: 🛠️ Cancels PO (before shipment)
    System->>Supplier: ⚙️ Sends Cancellation Notice
    System->>System: ⚙️ Updates PO Status = 'Cancelled'

    %% Reporting
    System->>Buyer: ⚙️ Generates Reconciliation / Exception Reports
```