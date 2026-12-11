# SiteSupplyHub - Data Model

## 1. Overview

SiteSupplyHub uses six SharePoint Lists to store application information.

All relationships are maintained through text-based IDs.

No SharePoint Lookup columns are used.

## 2. Materials

Purpose: Store construction material information.

| Column | Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| Category | Choice | Yes |
| Unit | Choice | Yes |
| OpeningStock | Number | Yes |
| ReorderLevel | Number | Yes |
| UnitPrice | Currency | Yes |
| IsActive | Yes/No | Yes |

Category choices:
- Cement
- Steel
- Bricks and Blocks
- Sand and Aggregate
- Concrete
- Tiles and Flooring
- Paint and Finishing
- Electrical
- Plumbing
- Other

Unit choices:
- Bags
- Kilograms
- Metric Tons
- Cubic Feet
- Cubic Meters
- Pieces
- Liters
- Boxes
- Units

## 3. Suppliers

Purpose: Store supplier information.

| Column | Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| SupplierID | Single line of text | Yes |
| ContactPerson | Single line of text | Yes |
| PhoneNumber | Single line of text | Yes |
| Email | Single line of text | No |
| Address | Multiple lines of text | Yes |
| City | Single line of text | Yes |
| SupplierStatus | Choice | Yes |

SupplierStatus choices:
- Active
- Inactive

## 4. ConstructionSites

Purpose: Store construction site information.

| Column | Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| SiteID | Single line of text | Yes |
| Location | Multiple lines of text | Yes |
| SiteEngineer | Single line of text | Yes |
| SiteEngineerEmail | Single line of text | No |
| StartDate | Date only | Yes |
| ExpectedCompletionDate | Date only | Yes |
| ProjectStatus | Choice | Yes |

ProjectStatus choices:
- Active
- Completed
- On Hold
- Cancelled

## 5. PurchaseOrders

Purpose: Store purchase order information.

| Column | Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| PurchaseOrderID | Single line of text | Yes |
| SupplierID | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| SiteID | Single line of text | Yes |
| OrderedQuantity | Number | Yes |
| UnitPrice | Currency | Yes |
| OrderDate | Date only | Yes |
| ExpectedDeliveryDate | Date only | Yes |
| ReceivedQuantity | Number | Yes |
| OrderStatus | Choice | Yes |
| Notes | Multiple lines of text | No |

OrderStatus choices:
- Draft
- Pending
- Approved
- Partially Received
- Received
- Cancelled

## 6. MaterialRequests

Purpose: Store material requirements from construction sites.

| Column | Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| RequestID | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| SiteID | Single line of text | Yes |
| RequestedQuantity | Number | Yes |
| RequestDate | Date only | Yes |
| RequiredDate | Date only | Yes |
| RequestedBy | Single line of text | Yes |
| RequestStatus | Choice | Yes |

RequestStatus choices:
- Pending
- Approved
- Rejected
- Fulfilled
- Cancelled

## 7. StockTransactions

Purpose: Store all stock movements.

| Column | Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| TransactionID | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| SiteID | Single line of text | No |
| TransactionType | Choice | Yes |
| Quantity | Number | Yes |
| TransactionDate | Date only | Yes |

TransactionType choices:
- Stock In
- Stock Out
- Stock Return

## 8. Relationships

The following relationships connect the six lists:

Materials.MaterialID
- PurchaseOrders.MaterialID
- MaterialRequests.MaterialID
- StockTransactions.MaterialID

Suppliers.SupplierID
- PurchaseOrders.SupplierID

ConstructionSites.SiteID
- PurchaseOrders.SiteID
- MaterialRequests.SiteID
- StockTransactions.SiteID

These relationships are implemented using Power Fx filtering and matching.

## 9. Inventory Calculation

AvailableStock = OpeningStock + StockIn + StockReturn - StockOut

StockIn:
Sum of Quantity where TransactionType = Stock In.

StockOut:
Sum of Quantity where TransactionType = Stock Out.

StockReturn:
Sum of Quantity where TransactionType = Stock Return.

## 10. Inventory Status

| Condition | Status |
|---|---|
| AvailableStock = 0 | Out of Stock |
| AvailableStock > 0 and AvailableStock <= ReorderLevel | Low Stock |
| AvailableStock > ReorderLevel | In Stock |

## 11. Important Data Rules

- All IDs are text values.
- IDs must be unique within their respective lists.
- OpeningStock is maintained in Materials.
- CurrentStock is not a SharePoint column.
- Available stock is calculated dynamically.
- Blank SiteID transactions are included in overall inventory.
- Site-specific reporting uses MaterialID and SiteID.
- PurchaseOrders.ReceivedQuantity is a tracking value only.
- Purchase receipts must create Stock In transactions.
- Fulfilled requests must create Stock Out transactions.
- Stock Out must not cause negative stock.
- Historical records must not be deleted simply because a material, supplier, or site becomes inactive.
