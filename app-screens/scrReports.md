
# Screen: Reports

## Screen Name
scrReports

## Purpose
Provide an analytical overview of material inventory, purchasing activity, supplier performance, material requests, construction sites, and stock movements.

Reports must use actual records from the six finalized SharePoint lists.

## Connected SharePoint Lists

1. Materials
2. Suppliers
3. ConstructionSites
4. PurchaseOrders
5. MaterialRequests
6. StockTransactions

## SharePoint Data Schema

### Materials
- Title
- MaterialID
- Category
- Unit
- OpeningStock
- ReorderLevel
- UnitPrice
- IsActive

### Suppliers
- Title
- SupplierID
- ContactPerson
- PhoneNumber
- Email
- Address
- City
- SupplierStatus

### ConstructionSites
- Title
- SiteID
- Location
- SiteEngineer
- SiteEngineerEmail
- StartDate
- ExpectedCompletionDate
- ProjectStatus

### PurchaseOrders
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

### MaterialRequests
- RequestID
- MaterialID
- SiteID
- RequestedQuantity
- RequestDate
- RequiredDate
- RequestedBy
- RequestStatus

### StockTransactions
- TransactionID
- MaterialID
- SiteID
- TransactionType
- Quantity
- TransactionDate

## Screen Layout

### 1. Header

Display:
- Title: Reports and Analytics
- Subtitle: Analyze inventory, purchasing, and construction material movements.
- Refresh Reports button

### 2. Report Filters

Provide:
- Start Date
- End Date
- Material Category
- Material
- Supplier
- Construction Site
- Purchase Order Status
- Request Status

Filters should affect the relevant reports.

### 3. Inventory Reports

Display the following KPIs:

**Total Active Materials**
Count Materials where IsActive = true.

**Total Available Stock**
Calculate available stock for each active material.

**Low Stock Materials**
Count active materials whose available stock is greater than zero and less than or equal to ReorderLevel.

**Out of Stock Materials**
Count active materials whose available stock equals zero.

#### Inventory Stock Table

Columns:
- MaterialID
- Material Name
- Category
- Unit
- OpeningStock
- Stock In
- Stock Out
- Stock Return
- Available Stock
- ReorderLevel
- Stock Status

Stock calculation:

Available Stock =
OpeningStock + Stock In + Stock Return - Stock Out

Use StockTransactions as the source for stock movements.

Do not use a CurrentStock column.

### 4. Stock Movement Report

Display stock movement totals:

- Total Stock In
- Total Stock Out
- Total Stock Return

Use StockTransactions.TransactionType and Quantity.

Provide a chart showing stock movement by transaction type.

Provide a transaction history table:
- TransactionID
- MaterialID
- SiteID
- TransactionType
- Quantity
- TransactionDate

Apply the selected date range.

### 5. Purchase Reports

Display:

**Total Purchase Orders**
Count all purchase orders.

**Pending Orders**
Count orders where OrderStatus = Pending.

**Approved Orders**
Count orders where OrderStatus = Approved.

**Partially Received Orders**
Count orders where OrderStatus = Partially Received.

**Received Orders**
Count orders where OrderStatus = Received.

**Total Purchase Value**
Calculate the sum of OrderedQuantity multiplied by UnitPrice for non-cancelled purchase orders.

#### Purchase Order Report Table

Columns:
- PurchaseOrderID
- SupplierID
- MaterialID
- SiteID
- OrderedQuantity
- ReceivedQuantity
- UnitPrice
- OrderDate
- ExpectedDeliveryDate
- OrderStatus

Provide:
- Purchase value by supplier chart.
- Purchase order status chart.
- Purchase activity over time chart.

Do not add ReceivedQuantity to inventory calculations. Stock receipts are already represented in StockTransactions.

### 6. Material Request Reports

Display:

**Total Requests**
Count all material requests.

**Pending Requests**
Count requests where RequestStatus = Pending.

**Approved Requests**
Count requests where RequestStatus = Approved.

**Fulfilled Requests**
Count requests where RequestStatus = Fulfilled.

**Rejected Requests**
Count requests where RequestStatus = Rejected.

#### Request Report Table

Columns:
- RequestID
- MaterialID
- SiteID
- RequestedQuantity
- RequestDate
- RequiredDate
- RequestedBy
- RequestStatus

Provide:
- Requests by status chart.
- Requests by construction site chart.
- Requested quantities by material chart.

### 7. Supplier Report

Display:
- Total Suppliers.
- Active Suppliers.
- Inactive Suppliers.
- Purchase order count by supplier.
- Purchase value by supplier.

Supplier report table:
- SupplierID
- Supplier Name
- City
- SupplierStatus
- Total Purchase Orders
- Total Purchase Value

Match PurchaseOrders.SupplierID with Suppliers.SupplierID.

### 8. Construction Site Report

Display:
- Total Sites.
- Active Sites.
- Completed Sites.
- On Hold Sites.
- Cancelled Sites.

Site report table:
- SiteID
- Site Name
- SiteEngineer
- StartDate
- ExpectedCompletionDate
- ProjectStatus
- Total Purchase Orders
- Total Material Requests

Match related records using SiteID.

### 9. Export and Print

Where supported, provide:
- Export report data to Excel or CSV.
- Print report.
- Download filtered report data.

Export only the records matching the selected filters.

## Business Rules

1. All reports must use the six finalized SharePoint lists.
2. Available stock must be calculated using OpeningStock and StockTransactions.
3. Stock In increases stock.
4. Stock Out decreases stock.
5. Stock Return increases stock.
6. Cancelled purchase orders must be excluded from purchase value totals.
7. PurchaseOrders.ReceivedQuantity must not be added to StockTransactions totals.
8. Material request approval does not change stock.
9. Fulfilled material requests should have corresponding Stock Out transactions.
10. Actual purchase receipts should have corresponding Stock In transactions.
11. Use exact SharePoint Choice values.
12. Do not assume nonexistent columns such as CurrentStock, ReferenceID, Remarks, ApprovedBy, or ApprovalDate.
13. Use MaterialID, SupplierID, and SiteID to connect related records.

## Power Apps Data Requirements

SharePoint data sources:
- Materials
- Suppliers
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

Recommended collections:
- colMaterials
- colSuppliers
- colSites
- colPurchaseOrders
- colMaterialRequests
- colStockTransactions

Refresh data before generating updated reports.

Use .Value when reading Choice columns.

Use the selected report date range to filter date-based records.

For large SharePoint lists, consider delegation limits and use delegable filtering wherever possible.

## UI Design Guidelines

- Professional analytics dashboard.
- Use KPI cards for important figures.
- Use charts for comparisons and trends.
- Use tables for detailed report records.
- Provide clear date and category filters.
- Use consistent colors and status indicators.
- Avoid overcrowding the screen.
- Ensure charts and tables are easy to read.
- Keep the design consistent with the other SiteSupplyHub screens.

## Expected Result

The Reports screen should provide a centralized analytical view of:

- Material inventory and stock status.
- Stock movement history.
- Purchase order activity and value.
- Material request status.
- Supplier activity.
- Construction site activity.

All figures must be calculated from actual SharePoint records and must follow the finalized inventory business rules.
