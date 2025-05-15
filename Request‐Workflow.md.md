# 📝 Request Workflow

## Step 1: Submit Purchase Request

**Role**: Requester

The requester submits a purchase request with item details and justification.

### Database Action

- `INSERT INTO PurchaseOrderRequest`

### Notes

- Validation checks may apply (budget limits, duplicates).
- Request must be associated with a department or cost center.

# 🧾 Procurement & PO Creation

## Step 2: Create Purchase Order
**Role**: Procurement Officer
Upon reviewing the request, the procurement officer drafts a PO.

### Database Actions

- `INSERT INTO PurchaseOrderHeader`
- `INSERT INTO PurchaseOrderDetail`

### Notes

- Vendor is selected from the `Vendor` table.
- PO is saved with initial status (e.g., `Draft`, `PendingApproval`).

# ✅ Approval Process

## Step 3: Review & Approve PO

**Role**: Approval Manager

The manager approves or rejects the PO.

### Database Action

- `UPDATE PurchaseOrderHeader SET Status = 'Approved'`  
  OR  
- `UPDATE PurchaseOrderHeader SET Status = 'Rejected'`

### Notes

- Approval history should be logged.
- Rejected POs may return to procurement for rework.

# 📤 Vendor Engagement

## Step 4: Send PO to Vendor

**Role**: Procurement Officer

After approval, the PO is sent to the vendor via email or system.

### Database Actions

- `SELECT` vendor contact info from `Vendor` table

### Notes

- Consider generating a PDF copy of the PO for emailing.
- Vendor confirmation may be stored or logged.

# 📦 Goods Delivery & Receipt

## Step 5: Receive & Verify Delivery

**Roles**: Vendor (delivers), Merchandiser (receives)

The merchandiser inspects and confirms the delivery.

### Database Action

- `INSERT INTO PurchaseOrderReceived`

### Notes

- Partial deliveries should be supported.
- Link receipt entry to merchandiser for accountability.

# 💰 Finance & PO Closure

## Step 6: Payment & Closure

**Role**: Finance Department

Payment is processed after goods receipt is confirmed.

### Database Actions

- Finance links payment to `PurchaseOrderHeader`
- `UPDATE PurchaseOrderHeader SET Status = 'Closed'`

### Notes

- Ensure all line items are received before closure.
- Trigger financial reports or accounting journal entries.

# 📋 Tables Reference

| Table Name              | Description                                                |
|------------------------|------------------------------------------------------------|
| `PurchaseOrderRequest` | Holds submitted purchase requisitions from requesters.     |
| `PurchaseOrderHeader`  | Main PO record, linked to vendor and status fields.        |
| `PurchaseOrderDetail`  | Line items per PO (items, quantity, price).                |
| `Vendor`               | Master list of vendors.                                    |
| `PurchaseOrderReceived`| Records confirmations of goods received.                   |
| `Merchandiser`         | Staff user who verifies and accepts deliveries.            |

# 📌 Business Rules

- Only approved vendors may be assigned to a PO.
- POs must be approved before sending to vendors.
- Goods must be received before payment can proceed.
- Partial delivery support must be enabled.
- All PO updates must be logged with timestamp and user.

# 🔐 Security & Audit

## Role-Based Access

| Role              | Permissions                        |
|------------------|-------------------------------------|
| Requester         | Create Purchase Requests            |
| Procurement       | Create & Edit Purchase Orders       |
| Approval Manager  | Approve or Reject Purchase Orders   |
| Merchandiser      | Confirm Goods Receipt               |
| Finance           | Process Payments & Close POs        |

## Audit Logging

- Track all status changes (Draft → Approved → Closed)
- Log user actions (who approved, who received)
- Use timestamps for all audit entries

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