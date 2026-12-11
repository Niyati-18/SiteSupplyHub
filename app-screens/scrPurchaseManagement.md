
# Screen: Purchase Management

## Screen Name
scrPurchaseManagement

## Purpose
Manage purchase orders for construction materials.

Users should be able to create purchase orders, monitor order progress, record received quantities, and view purchase history.

## Connected SharePoint Lists

1. PurchaseOrders
2. Suppliers
3. Materials
4. ConstructionSites
5. StockTransactions

## SharePoint Schema

### PurchaseOrders

| Column | SharePoint Type |
|---|---|
| Title | Single line of text |
| PurchaseOrderID | Single line of text |
| SupplierID | Single line of text |
| MaterialID | Single line of text |
| SiteID | Single line of text |
| OrderedQuantity | Number |
| UnitPrice | Currency |
| OrderDate | Date only |
| ExpectedDeliveryDate | Date only |
| ReceivedQuantity | Number |
| OrderStatus | Choice |
| Notes | Multiple lines of text |

OrderStatus choices:
- Draft
- Pending
- Approved
- Partially Received
- Received
- Cancelled

### Related Lists

Suppliers:
- SupplierID
- Title
- SupplierStatus

Materials:
- MaterialID
- Title
- Unit
- UnitPrice
- IsActive

ConstructionSites:
- SiteID
- Title
- ProjectStatus

StockTransactions:
- TransactionID
- MaterialID
- SiteID
- TransactionType
- Quantity
- TransactionDate

## Screen Layout

### 1. Header

Display:
- Title: Purchase Management
- Subtitle: Create and monitor material purchase orders.
- Create Purchase Order button
- Refresh button

### 2. Summary Cards

**Total Purchase Orders**
Count all purchase orders.

**Pending Orders**
Count orders with OrderStatus = Pending.

**Approved Orders**
Count orders with OrderStatus = Approved.

**Partially Received**
Count orders with OrderStatus = Partially Received.

**Received Orders**
Count orders with OrderStatus = Received.

**Total Purchase Value**
Calculate the sum of OrderedQuantity multiplied by UnitPrice for purchase orders that are not Cancelled.

### 3. Search and Filters

Provide:
- Search by PurchaseOrderID.
- Supplier filter.
- Material filter.
- Construction Site filter.
- Order Status filter.
- Order Date filter.

### 4. Purchase Order Table

Display:

| Column | Source |
|---|---|
| Purchase Order ID | PurchaseOrderID |
| Supplier | SupplierID matched with Suppliers |
| Material | MaterialID matched with Materials |
| Site | SiteID matched with ConstructionSites |
| Ordered Quantity | OrderedQuantity |
| Received Quantity | ReceivedQuantity |
| Unit Price | UnitPrice |
| Order Date | OrderDate |
| Expected Delivery | ExpectedDeliveryDate |
| Status | OrderStatus |

Each row should provide:
- View Details
- Edit Order
- Update Receipt

### 5. Create Purchase Order Form

Fields:
- PurchaseOrderID
- SupplierID
- MaterialID
- SiteID
- OrderedQuantity
- UnitPrice
- OrderDate
- ExpectedDeliveryDate
- ReceivedQuantity
- OrderStatus
- Notes

Form behavior:

- Supplier dropdown displays only active suppliers.
- Material dropdown displays only active materials.
- Site dropdown displays only active construction sites.
- Supplier dropdown uses SupplierID.
- Material dropdown uses MaterialID.
- Site dropdown uses SiteID.
- Default ReceivedQuantity = 0.
- Default OrderStatus = Draft.
- UnitPrice may be prefilled from the selected material's UnitPrice but must remain editable.

Validation:
- PurchaseOrderID must be unique.
- SupplierID is required.
- MaterialID is required.
- SiteID is required.
- OrderedQuantity must be greater than zero.
- UnitPrice must be zero or greater.
- OrderDate is required.
- ExpectedDeliveryDate must not be earlier than OrderDate.
- ReceivedQuantity must be between zero and OrderedQuantity.

### 6. Purchase Order Details

Display:
- PurchaseOrderID
- Supplier details
- Material details
- Construction site
- OrderedQuantity
- ReceivedQuantity
- UnitPrice
- Total Order Value
- OrderDate
- ExpectedDeliveryDate
- OrderStatus
- Notes

Total Order Value = OrderedQuantity * UnitPrice.

### 7. Update Receipt Section

Allow users to record material received against an approved purchase order.

Display:
- PurchaseOrderID
- MaterialID
- SiteID
- OrderedQuantity
- Previously Received Quantity
- Remaining Quantity

Allow entry of:
- Newly Received Quantity
- Receipt Date

Validation:
- Newly Received Quantity must be greater than zero.
- Cumulative ReceivedQuantity must not exceed OrderedQuantity.
- Only Approved or Partially Received orders can receive additional quantities.
- Cancelled orders cannot receive materials.

When a receipt is recorded:

1. Increase PurchaseOrders.ReceivedQuantity.
2. Update OrderStatus:
   - ReceivedQuantity = 0: retain current applicable status.
   - ReceivedQuantity < OrderedQuantity: Partially Received.
   - ReceivedQuantity = OrderedQuantity: Received.
3. Create a corresponding StockTransactions record.
4. Generate a unique TransactionID.
5. Set TransactionType = Stock In.
6. Set Quantity = newly received quantity.
7. Set MaterialID and SiteID from the purchase order.
8. Set TransactionDate to the receipt date.

The purchase order receipt and stock transaction must be handled together as reliably as possible. Avoid duplicate stock transactions if a save is retried.

## Business Rules

1. Each purchase order represents one material for one construction site.
2. Only active suppliers, materials, and sites are selectable for new orders.
3. ReceivedQuantity cannot exceed OrderedQuantity.
4. ReceivedQuantity must not be negative.
5. Cancelled purchase orders cannot receive materials.
6. Every actual material receipt must create a Stock In transaction.
7. StockTransactions is the source of truth for inventory movements.
8. Do not add PurchaseOrders.ReceivedQuantity directly to stock calculations.
9. PurchaseOrderID must be unique.
10. Do not assume Lookup columns; IDs are stored as text.

## Navigation

- Dashboard - scrDashboard
- Material Inventory - scrMaterialInventory
- Supplier Management - scrSupplierManagement
- Material Requests - scrMaterialRequests
- Stock Transactions - scrStockTransactions
- Site Management - scrSiteManagement
- Reports - scrReports

## Power Apps Data Requirements

SharePoint data sources:
- PurchaseOrders
- Suppliers
- Materials
- ConstructionSites
- StockTransactions

Recommended collections:
- colPurchaseOrders
- colSuppliers
- colMaterials
- colSites
- colStockTransactions

Use .Value when reading OrderStatus, SupplierStatus, IsActive, and ProjectStatus as appropriate.

Match related records using SupplierID, MaterialID, and SiteID.

Use Patch with appropriate Choice records when updating Choice columns.

## UI Design Guidelines

- Professional purchase-management interface.
- Clear order status badges.
- Summary cards at the top.
- Searchable purchase order table.
- Well-organized create and edit forms.
- Receipt entry panel with quantity validation.
- Clear distinction between ordered, received, and remaining quantities.

## Expected Result

Users should be able to create and monitor purchase orders, update receipt quantities, and automatically record received materials as Stock In transactions.
