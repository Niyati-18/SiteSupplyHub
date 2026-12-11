
# Reports Screen – SiteSupplyHub

## 1. Screen Overview

Screen Name: scrReports

Purpose:
The Reports screen provides a consolidated view of construction material inventory, purchases, requests, stock movements, and site-wise material usage.

It helps managers understand material availability, expenses, and consumption.

## 2. Screen Layout

### A. Header
- Screen title: Reports
- Subtitle: Analyze material inventory and construction site activities.
- Refresh button
- Report Date Filter

### B. Summary Cards

Display:

1. Total Materials
   - Number of registered materials.

2. Total Purchase Value
   - Total value of recorded purchase orders.

3. Total Material Issued
   - Total quantity of materials issued.

4. Low Stock Materials
   - Number of materials requiring replenishment.

### C. Inventory Reports

Display:
- Material-wise available stock.
- Material category distribution.
- Low-stock materials.
- Out-of-stock materials.

### D. Purchase Reports

Display:
- Total purchase value.
- Supplier-wise purchase value.
- Purchase order status distribution.
- Recent purchase history.

### E. Material Request Reports

Display:
- Total material requests.
- Pending requests.
- Approved requests.
- Rejected requests.
- Site-wise request summary.

### F. Stock Movement Reports

Display:
- Total stock received.
- Total stock issued.
- Total stock returned.
- Material-wise stock movement.
- Site-wise material consumption.

### G. Report Filters

Provide:
- Date range.
- Material category.
- Material name.
- Supplier.
- Construction site.
- Transaction type.

## 3. Data Sources

SharePoint lists:

- Materials
- Suppliers
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

## 4. Business Logic

- All reports must use actual SharePoint data.
- Calculate available stock using stock transactions and opening stock.
- Calculate purchase value using purchase order records.
- Calculate issued quantities using Stock Out transactions.
- Calculate returned quantities using Stock Return transactions.
- Apply selected date filters to transaction and purchase reports.
- Update report figures when data is refreshed.
- Avoid counting the same stock transaction more than once.

## 5. User Interface Guidelines

- Use a professional reporting dashboard.
- Use charts for category and status distribution.
- Use tables for detailed material and purchase reports.
- Use consistent colors across all reports.
- Keep filters accessible.
- Maintain clear labels and readable figures.

## 6. Functional Requirements

- Display inventory reports.
- Display purchase reports.
- Display material request reports.
- Display stock movement reports.
- Filter reports by date and category.
- Filter reports by supplier and construction site.
- Refresh report data.
- Navigate to relevant records from report summaries.

## 7. Important Rules

- Use only the existing six SharePoint lists.
- Do not hardcode report values.
- Do not create additional SharePoint lists.
- Ensure report calculations match dashboard calculations.
- Do not modify source records from the Reports screen.
- Reports are intended for viewing and analysis.
