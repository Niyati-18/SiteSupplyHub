
# Dashboard Screen – SiteSupplyHub

## 1. Screen Overview
Screen Name: scrDashboard

Purpose:
The Dashboard provides an overview of construction material inventory, stock availability, purchase activities, material requests, and construction site operations.

It helps administrators and managers monitor material-related activities from one place.

## 2. Dashboard Layout

The screen should contain the following sections:

### A. Header
- Application name: SiteSupplyHub
- Screen title: Dashboard
- Welcome message
- Current date
- Refresh button
- User profile section

### B. Summary Cards

Display the following statistics:

1. Total Materials
   - Count of all registered materials.

2. Total Available Stock
   - Total available material quantity.

3. Low Stock Materials
   - Number of materials whose available quantity is at or below the reorder level.

4. Pending Requests
   - Number of material requests awaiting approval.

5. Pending Purchases
   - Number of purchase orders that are not yet fully received.

6. Total Purchase Cost
   - Total value of purchase orders.

### C. Inventory Overview
Display:
- Material category distribution.
- Available stock by material.
- Low-stock material summary.

### D. Purchase Overview
Display:
- Total purchase orders.
- Pending orders.
- Completed orders.
- Recent purchase activity.

### E. Material Request Overview
Display:
- Pending requests.
- Approved requests.
- Rejected requests.
- Recently submitted requests.

### F. Recent Stock Transactions
Display the latest stock movements:
- Transaction ID
- Material name
- Construction site
- Transaction type
- Quantity
- Transaction date

### G. Low Stock Alerts
Show materials that need replenishment:
- Material name
- Available quantity
- Reorder level
- Unit

## 3. Data Sources

Connect the following SharePoint lists:

- Materials
- Suppliers
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

## 4. Business Logic

- All dashboard figures must be calculated dynamically from SharePoint data.
- Available stock must be calculated using stock transactions.
- Stock received increases available stock.
- Stock issued decreases available stock.
- Stock returned increases available stock.
- Low stock is identified when available stock is less than or equal to the reorder level.
- Pending requests must be calculated using request status.
- Purchase expenses must be calculated using purchase order values.
- Dashboard information must refresh when the user selects Refresh.

## 5. User Interface Guidelines

- Use a professional construction-management dashboard design.
- Use a clean light background.
- Use summary cards with clear labels and icons.
- Use charts for inventory and purchase analysis.
- Use tables for recent transactions and alerts.
- Maintain consistent spacing and alignment.
- Use green for completed or healthy stock.
- Use orange for pending activities.
- Use red for low-stock alerts.
- Use blue for general information.

## 6. Functional Requirements

- Refresh dashboard data.
- Navigate to the relevant screen when a dashboard card is selected.
- Open material details from inventory summaries.
- Open request details from pending request summaries.
- Open purchase details from purchase summaries.
- Display updated information after stock transactions.

## 7. Important Rules

- Do not use manually hardcoded dashboard statistics.
- Do not create additional SharePoint lists.
- Do not duplicate stock calculations across unrelated formulas.
- Use the existing six SharePoint lists.
- Ensure all displayed figures are based on actual application data.
