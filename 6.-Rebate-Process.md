# 💰 Rebates: Vendor vs. Retailer Perspective

## 🛒 What Is a Rebate?

A rebate is a post-transaction financial incentive a vendor (supplier) offers to a retailer. It's typically based on the retailer’s purchasing behaviour over a specific period (e.g., volume, spend, product mix) and is used to drive sales, loyalty, and margin.

## 🔹 Vendor Perspective (Supplier)

### Why Vendors Offer Rebates

- Incentivise larger or more frequent orders  
- Reward loyalty or commitment to a product line  
- Drive distribution of new or strategic SKUs  
- Offload surplus inventory or boost seasonal items  

### Types of Vendor Rebates

1. **Volume-Based**  
   _Example: Buy 1,000 CASEs in Q2, earn $1 per CASE_

2. **Value-Based**  
   _Example: Spend over $100,000 on brand A, get 2% back_

3. **Growth Rebates**  
   _Example: 10% YoY growth in purchase volume unlocks $2,000_

4. **Mix/Bundle Incentives**  
   _Example: Buy 500 units of Item A + Item B = $500 bonus_

5. **Conditional Rebates**  
   _Example: Valid only if payment terms are met or sales targets achieved_

### Vendor Considerations

- Define clear rules (UOMs, tiers, timeframes)  
- Track performance (by item, location, buyer)  
- Prevent rebate leakage through accurate matching  
- Align finance via accrual visibility  

---

## 🔹 Retailer Perspective (Buyer)

### Why Retailers Care About Rebates

- Improve profit margin after purchase  
- Enable promotional pricing funded by rebates  
- Prioritize categories with stronger vendor support  
- Influence assortment planning and negotiations  

### Retailer Rebate Lifecycle

1. **Agreement**  
   Commercial team negotiates rebate deal (volume, value, tiers)

2. **Tracking**  
   PMM logs purchases and matches against rebate terms

3. **Accrual**  
   Finance accrues expected rebates (monthly or quarterly)

4. **Claim**  
   Retailer submits claim or system auto-applies earned rebate

5. **Settlement**  
   Vendor approves and rebate is credited, paid, or offset

### Retailer Considerations

- Ensure accurate UOM/item mapping for calculations  
- Avoid lost income through robust tracking  
- Some rebates require compliance or sell-through  
- Key tool for maximising back margin

## 🔄 Example Scenario

| Component          | Description                                |
|--------------------|--------------------------------------------|
| Vendor Offer       | $1.50 per CASE for 500+ CASEs of Brand X   |
| Timeframe          | January–March                              |
| Retailer Buys      | 600 CASEs over 3 months                    |
| Rebate Earned      | 600 × $1.50 = **$900**                     |
| Outcome            | $900 accrued and paid or offset by vendor  |

## Rebate Process Flow Diagram
I provide a sequence diagram showcasing the various steps, actions, or activities to exemplify the process visually.

```mermaid
sequenceDiagram
User->>SYSTEM: Submit Purchase Transactions
SYS->>DB: Store ItemID, UOM, Quantity, Date
loop For each transaction
    SYS->>DB: Fetch Item_UOM conversion factor
    SYS->>Rebate: Normalise Quantity to base UOM
end

SYS->>Rebate: Request applicable rebate for ItemID, Period
Rebate->>DB: Lookup RebateProgram
Rebate->>DB: Fetch RebateUOMs and RebateTiers

Rebate->>DB: Fetch and normalise purchases within the date range
Rebate->>Rebate: Aggregate normalised quantity

alt Matches Tier
    Rebate->>Rebate: Match to appropriate RebateTier
    Rebate->>SYS: Return TotalQty and RebateAmount
    SYS->>User: Display/Apply Earned Rebate
else No eligible quantity
    Rebate->>SYS: Return zero rebate
    SYS->>User: Inform not eligible
end
```