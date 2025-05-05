In a retail solution like Replenix, the relationship between Price Zones, Price Events, and Cost Price Events is a structured flow that supports strategic pricing, procurement, and margin management. Here's how they tie together:

## RELATIONSHIP OVERVIEW

| Component        | Purpose                            | Scope                  | Tied To       |
|------------------|-------------------------------------|-------------------------|---------------|
| Price Zone       | Groups stores/locations for pricing | Sales / Stores / Regions | Price Events  |
| Price Event      | Defines retail pricing changes      | Product × Price Zone    | Price Zones   |
| Cost Price Event | Captures cost changes from vendors  | Product × Vendor        | Procurement   |


## 1. Jurisdiction-Based Pricing
Stores within the same zone (e.g., province, tax jurisdiction, metro area) may share:

* Base prices
* Promotional offers
* Tax rules
* Legal price restrictions
This enables mass pricing updates with zone-level rules.

## 2. Zone-Level Price Events
In systems like Replenix Pricing, you can apply a Price Event or Strategy to a Zone, which then:
- Propagates prices to all associated locations
- Allows one-time setup and bulk execution

```
PriceEventID = 1234
ZoneID = 'SOUTH_EAST'
Discount = 10%
EffectiveDate = '2025-06-01'
```
## 3. Performance-Based Pricing Zones
You may define performance zones (e.g., high-margin, low-volume areas) to test different price points:
- Test premium pricing in urban zones
- Discount in high-competition rural zones

## 4. Multi-Tier Pricing Across Zones
- Prices can be tiered:
-Zone A: Standard price
- Zone B: +10% due to delivery costs or demand
- Zone C: -5% due to price sensitivity
This is useful when SKU costs or demand vary across regions.

### Benefits of Zone-Based Pricing:
- Mass price rollout
- Simplified compliance with regional regulations
- Targeted pricing strategies
- Easier analytics by zone (e.g., pricing impact by region)

## 5. Data Entities (TSQL)
A Price Zone is a logical grouping of stores or locations that should share the same retail price
Examples:
- Urban_HighIncome
- Rural_LowCost
- Southern_Region
Helps standardise pricing strategies across regions.

```
-- =============================================
-- PriceZone: Defines pricing zones for stores
-- =============================================
CREATE TABLE PriceZone (
    ZoneID INT IDENTITY(1,1) PRIMARY KEY,
    ZoneName NVARCHAR(100) NOT NULL,
    Description NVARCHAR(255) NULL,
    IsActive BIT NOT NULL DEFAULT 1,
    CreatedDate DATETIME NOT NULL DEFAULT GETDATE()
);
```
#### 2. Price Events
A Price Event applies a new retail price for a specific SKU or group of SKUs, per zone. 
It can also define temporary promotions or clearance pricing. Tied to Price Zones for roll-out:
- One event can update prices across many stores if they share the same zone.
```
-- =============================================
-- PriceEvent: Retail price change per zone
-- =============================================
CREATE TABLE PriceEvent (
    PriceEventID INT IDENTITY(1,1) PRIMARY KEY,
    SKU NVARCHAR(50) NOT NULL,
    ZoneID INT NOT NULL,
    NewPrice DECIMAL(18, 4) NOT NULL,
    EffectiveDate DATE NOT NULL,
    EndDate DATE NULL,
    EventType NVARCHAR(50),  -- e.g., 'Regular', 'Promotion', 'Clearance'
    CreatedBy NVARCHAR(100),
    CreatedDate DATETIME NOT NULL DEFAULT GETDATE(),
    IsApproved BIT NOT NULL DEFAULT 0,
    FOREIGN KEY (ZoneID) REFERENCES PriceZone(ZoneID)
);
```

```
-- ====================================================
-- CostPriceEvent: Vendor cost change at SKU level
-- ====================================================
CREATE TABLE CostPriceEvent (
    CostPriceEventID INT IDENTITY(1,1) PRIMARY KEY,
    SKU NVARCHAR(50) NOT NULL,
    VendorID INT NOT NULL,
    CostPrice DECIMAL(18, 4) NOT NULL,
    EffectiveStartDate DATE NOT NULL,
    Reason NVARCHAR(255),
    CreatedBy NVARCHAR(100),
    CreatedDate DATETIME NOT NULL DEFAULT GETDATE(),
    ApprovedBy NVARCHAR(100),
    ApprovedDate DATETIME NULL,
    IsApproved BIT NOT NULL DEFAULT 0
    -- FOREIGN KEY (VendorID) REFERENCES Vendor(VendorID) -- If vendor table exists
);
```

```
-- =============================================
-- Store: Stores/locations tied to a price zone
-- =============================================
CREATE TABLE Store (
    StoreID INT IDENTITY(1,1) PRIMARY KEY,
    StoreName NVARCHAR(150) NOT NULL,
    ZoneID INT NOT NULL,
    Address NVARCHAR(255),
    City NVARCHAR(100),
    State NVARCHAR(100),
    Country NVARCHAR(100),
    IsActive BIT NOT NULL DEFAULT 1,
    CreatedDate DATETIME NOT NULL DEFAULT GETDATE(),
    FOREIGN KEY (ZoneID) REFERENCES PriceZone(ZoneID)
);
```

## 6. Summary
- Price Zones are used to roll out Price Events efficiently across grouped stores.
- Cost Price Events can trigger or inform retail price changes via Price Events.
The system allows upstream cost changes to cascade into downstream pricing strategy—with zone-based control.