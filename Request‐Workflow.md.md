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
