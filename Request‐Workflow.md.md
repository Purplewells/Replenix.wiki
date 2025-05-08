# 📝 Request Workflow

## Step 1: Submit Purchase Request

**Role**: Requester

The requester submits a purchase request with item details and justification.

### Database Action

- `INSERT INTO PurchaseOrderRequest`

### Notes

- Validation checks may apply (budget limits, duplicates).
- Request must be associated with a department or cost center.
