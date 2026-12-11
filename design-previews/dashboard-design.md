
# Dashboard Design - SiteSupplyHub

## Screen Name
scrDashboard

## Design Objective
Create a modern, professional construction material management dashboard that gives users a complete overview of inventory, suppliers, purchase orders, material requests, and construction sites.

The dashboard should communicate important information quickly without overcrowding the screen.

## Overall Layout

Use a clean desktop-first dashboard layout.

Structure:

1. Left navigation sidebar.
2. Top header.
3. KPI summary cards.
4. Inventory overview.
5. Low stock alerts.
6. Recent purchase orders.
7. Recent material requests.
8. Recent stock transactions.
9. Construction sites overview.

## 1. Navigation Sidebar

Create a fixed vertical sidebar on the left.

Display:
- SiteSupplyHub logo or application icon.
- Application name: SiteSupplyHub.
- Dashboard
- Material Inventory
- Supplier Management
- Purchase Management
- Material Requests
- Stock Transactions
- Site Management
- Reports

Design:
- Dark navy sidebar.
- White navigation text.
- Simple line icons.
- Highlight the selected screen.
- Consistent spacing between navigation items.
- Optional collapsible sidebar.

## 2. Top Header

Display:
- Page title: Dashboard.
- Subtitle: Construction Material Management Overview.
- Current date.
- User profile icon.
- Refresh action.

Use a clean white header with subtle separation from the main content.

## 3. KPI Summary Cards

Display six cards in a responsive grid.

### Card 1 - Total Materials
- Icon: Boxes.
- Value: Count of active materials.
- Label: Total Materials.

### Card 2 - Active Suppliers
- Icon: Truck.
- Value: Count of active suppliers.
- Label: Active Suppliers.

### Card 3 - Active Sites
- Icon: Building.
- Value: Count of active construction sites.
- Label: Active Sites.

### Card 4 - Pending Orders
- Icon: Shopping Cart.
- Value: Count of purchase orders with Pending status.
- Label: Pending Orders.

### Card 5 - Pending Requests
- Icon: Clipboard List.
- Value: Count of material requests with Pending status.
- Label: Pending Requests.

### Card 6 - Low Stock Items
- Icon: Alert Triangle.
- Value: Count of active materials with low or zero stock.
- Label: Low Stock Items.

Card styling:
- White background.
- Rounded corners.
- Subtle shadow or light border.
- Small icon container.
- Large readable numeric value.
- Clear label.
- Consistent card dimensions.

## 4. Inventory Overview

Section title: Inventory Overview.

Display:
- Total Available Stock.
- Low Stock Materials.
- Out of Stock Materials.

Include a category-wise inventory visualization.

Suggested chart:
- Horizontal bar chart.
- Material Category on the vertical axis.
- Available Stock on the horizontal axis.

Available stock calculation:

OpeningStock + Stock In + Stock Return - Stock Out.

Use Materials and StockTransactions.

Do not use a CurrentStock column.

## 5. Low Stock Alerts

Section title: Low Stock Alerts.

Display a compact table with:
- Material Name.
- MaterialID.
- Category.
- Available Stock.
- Reorder Level.
- Stock Status.

Use clear status indicators:

- Out of Stock: Red.
- Low Stock: Amber.
- In Stock: Green.

Display only active materials with available stock less than or equal to ReorderLevel.

Add a View All Inventory action.

## 6. Recent Purchase Orders

Section title: Recent Purchase Orders.

Display the latest five records.

Columns:
- PurchaseOrderID.
- SupplierID.
- MaterialID.
- SiteID.
- OrderedQuantity.
- ReceivedQuantity.
- OrderStatus.

Use small status badges:
- Draft: Grey.
- Pending: Amber.
- Approved: Blue.
- Partially Received: Purple.
- Received: Green.
- Cancelled: Red.

Add a View All Orders action.

## 7. Recent Material Requests

Section title: Recent Material Requests.

Display the latest five records.

Columns:
- RequestID.
- MaterialID.
- SiteID.
- RequestedQuantity.
- RequestedBy.
- RequestStatus.

Use status badges:
- Pending: Amber.
- Approved: Blue.
- Rejected: Red.
- Fulfilled: Green.
- Cancelled: Grey.

Add a View All Requests action.

## 8. Recent Stock Transactions

Section title: Recent Stock Movements.

Display the latest five transactions.

Columns:
- TransactionID.
- MaterialID.
- SiteID.
- TransactionType.
- Quantity.
- TransactionDate.

Use distinct visual indicators:
- Stock In: Green.
- Stock Out: Red.
- Stock Return: Blue.

Add a View All Transactions action.

## 9. Construction Sites Overview

Section title: Construction Sites.

Display:
- Site Name.
- SiteID.
- Site Engineer.
- Location.
- Project Status.

Use status badges:
- Active: Green.
- Completed: Blue.
- On Hold: Amber.
- Cancelled: Red.

Add a View All Sites action.

## Color Palette

Primary:
- Deep Navy: #172B4D.
- Dark Blue: #203B63.
- Accent Blue: #3B82F6.

Supporting:
- Background: #F4F6FA.
- Card Background: #FFFFFF.
- Main Text: #1F2937.
- Secondary Text: #64748B.
- Border: #E2E8F0.

Status:
- Success: #16A34A.
- Warning: #F59E0B.
- Danger: #DC2626.
- Information: #2563EB.
- Neutral: #64748B.

## Typography

- Use Segoe UI or Aptos.
- Page title: 24-28 px.
- Section headings: 16-18 px.
- KPI values: 26-32 px.
- Body text: 13-15 px.
- Supporting labels: 11-12 px.

## Responsive Behavior

Desktop:
- Six KPI cards arranged in two rows or a responsive grid.
- Inventory overview and low stock alerts can appear side by side.
- Recent tables should use available width.

Tablet:
- KPI cards arranged in two columns.
- Sections stacked where necessary.

Mobile:
- Single-column layout.
- Collapsible navigation.
- Tables should use a compact or card-based presentation.

## Interaction Guidelines

- KPI cards should be clickable where appropriate.
- Refresh should reload the required SharePoint data.
- Table rows should open the relevant details.
- Navigation items should open their corresponding screens.
- Loading indicators should appear during data refresh.
- Empty states should provide helpful messages.

## Final Design Goal

The dashboard should look like a professional enterprise construction management application.

It must be informative, balanced, easy to navigate, and fully consistent with the SiteSupplyHub design system.
