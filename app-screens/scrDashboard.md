
# Screen: Dashboard

## Screen Name
scrDashboard

## Purpose
The Dashboard is the main landing screen of SiteSupplyHub. It provides a quick overview of construction material inventory, suppliers, purchase orders, material requests, construction sites, and stock movements.

The dashboard should help users understand the current inventory position and identify pending actions without opening individual screens.

## Connected SharePoint Lists

The dashboard uses these six SharePoint lists:

1. Materials
2. Suppliers
3. ConstructionSites
4. PurchaseOrders
5. MaterialRequests
6. StockTransactions

Use the exact SharePoint column names defined in the data model. Do not assume additional columns.

## Dashboard Layout

Create a professional, modern, clean dashboard with the following sections:

### 1. Header Section

Display:
- Welcome message: "Welcome to SiteSupplyHub"
- Current date
- Short description: "Construction Material Management Dashboard"
- User profile information

### 2. KPI Summary Cards

Display six KPI cards.

#### Card 1: Total Materials
- Data Source: Materials
- Calculation: Count of active materials.
- Condition: IsActive = true.
- Label: Total Materials

#### Card 2: Active Suppliers
- Data Source: Suppliers
- Calculation: Count of suppliers where SupplierStatus = "Active".
- Label: Active Suppliers

#### Card 3: Active Construction Sites
- Data Source: ConstructionSites
- Calculation: Count of sites where ProjectStatus = "Active".
- Label: Active Sites

#### Card 4: Pending Purchase Orders
- Data Source: PurchaseOrders
- Calculation: Count of purchase orders where OrderStatus = "Pending".
- Label: Pending Orders

#### Card 5: Pending Material Requests
- Data Source: MaterialRequests
- Calculation: Count of requests where RequestStatus = "Pending".
- Label: Pending Requests

#### Card 6: Low Stock Materials
- Data Source: Materials and StockTransactions
- Calculation: Count of active materials whose available stock is less than or equal to their ReorderLevel.
- Label: Low Stock Items

### 3. Inventory Overview

Display a section titled "Inventory Overview".

Show:
- Total active materials.
- Total available stock.
- Low stock material count.
- Out of stock material count.

Available stock must be calculated using:

Available Stock =
OpeningStock + Stock In + Stock Return - Stock Out

Important:
- Stock In increases inventory.
- Stock Out decreases inventory.
- Stock Return increases inventory.
- Only transactions for the relevant MaterialID should be included.
- Calculate stock separately for each MaterialID and SiteID when site-level stock is displayed.
- For overall material inventory, aggregate the stock across all sites and central inventory.
- Never use a manually maintained CurrentStock column.

### 4. Low Stock Alert Section

Section title: "Low Stock Alerts"

Display a table containing:
- Material Name
- MaterialID
- Category
- Available Stock
- Reorder Level
- Stock Status

Stock Status:
- Out of Stock: Available Stock = 0.
- Low Stock: Available Stock > 0 and Available Stock <= ReorderLevel.
- In Stock: Available Stock > ReorderLevel.

Only display active materials that are low on stock or out of stock.

Provide a button:
"View All Inventory"

Action:
Navigate to scrMaterialInventory.

### 5. Recent Purchase Orders

Section title: "Recent Purchase Orders"

Display the latest five purchase orders.

Columns:
- PurchaseOrderID
- SupplierID
- MaterialID
- SiteID
- OrderedQuantity
- ReceivedQuantity
- OrderStatus

Sort by OrderDate in descending order.

Provide a button:
"View All Orders"

Action:
Navigate to scrPurchaseManagement.

### 6. Recent Material Requests

Section title: "Recent Material Requests"

Display the latest five requests.

Columns:
- RequestID
- MaterialID
- SiteID
- RequestedQuantity
- RequestedBy
- RequestStatus

Sort by RequestDate in descending order.

Provide a button:
"View All Requests"

Action:
Navigate to scrMaterialRequests.

### 7. Recent Stock Transactions

Section title: "Recent Stock Movements"

Display the latest five stock transactions.

Columns:
- TransactionID
- MaterialID
- SiteID
- TransactionType
- Quantity
- TransactionDate

Sort by TransactionDate in descending order.

Provide a button:
"View All Transactions"

Action:
Navigate to scrStockTransactions.

### 8. Construction Sites Overview

Section title: "Construction Sites"

Display:
- Site Name
- SiteID
- Location
- Site Engineer
- Project Status

Show active construction sites first.

Provide a button:
"View All Sites"

Action:
Navigate to scrSiteManagement.

## Navigation

The dashboard must provide navigation to:

1. Dashboard - scrDashboard
2. Material Inventory - scrMaterialInventory
3. Supplier Management - scrSupplierManagement
4. Purchase Management - scrPurchaseManagement
5. Material Requests - scrMaterialRequests
6. Stock Transactions - scrStockTransactions
7. Site Management - scrSiteManagement
8. Reports - scrReports

## Power Apps Data Requirements

Use these SharePoint data sources:

- Materials
- Suppliers
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

Use collections where appropriate to improve dashboard performance.

Recommended collection names:

- colMaterials
- colSuppliers
- colSites
- colPurchaseOrders
- colMaterialRequests
- colStockTransactions

Ensure the collections are refreshed when the dashboard loads or when relevant data changes.

Use the exact SharePoint column names and correct data types in all Power Fx formulas.

For SharePoint Choice columns, use the appropriate .Value syntax when reading their values.

## Business Rules

1. Only active materials should be available for new purchase orders and material requests.
2. Only active suppliers should be selectable in new purchase orders.
3. Only active construction sites should be available for new operational transactions.
4. Only approved material requests can be issued.
5. Every actual stock movement must be recorded in StockTransactions.
6. Available stock must never be edited manually.
7. Stock calculations must use OpeningStock and StockTransactions.
8. Purchase order receipts must not be counted twice.
9. Transaction quantities must always be positive.
10. Cancelled purchase orders and rejected or cancelled material requests must not create stock movements.

## UI Design Guidelines

- Professional construction-management dashboard.
- Clean and modern layout.
- Use a consistent color palette.
- Use cards for KPI statistics.
- Use tables for recent records and alerts.
- Use clear icons for inventory, suppliers, orders, requests, sites and reports.
- Use status badges with distinguishable colors.
- Use readable typography and consistent spacing.
- Ensure responsive layout for different screen sizes.
- Avoid unnecessary decorative elements.
- Keep the dashboard informative without overcrowding it.

## Expected Result

The final dashboard should provide a centralized view of:

- Material availability.
- Inventory alerts.
- Supplier availability.
- Purchase order progress.
- Material request status.
- Recent stock movements.
- Construction site status.

All displayed information must be dynamically connected to the six SharePoint lists.
