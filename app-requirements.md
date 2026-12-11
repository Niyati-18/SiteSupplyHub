# SiteSupplyHub - Application Requirements

## 1. Project Overview

SiteSupplyHub is a Construction Material Management System developed using Microsoft Power Apps Canvas and SharePoint.

The application provides a centralized platform for managing material inventory, suppliers, purchase orders, material requests, stock movements, and construction sites.

## 2. Project Goals

- Centralize construction material management.
- Improve inventory visibility.
- Track material purchasing.
- Manage construction site requirements.
- Monitor stock movements.
- Reduce manual record keeping.
- Provide useful management reports.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | Power Apps Canvas |
| Backend | SharePoint Lists |
| Application Logic | Power Fx |
| Workflow Automation | Power Automate |
| Documentation | GitHub |

## 4. SharePoint Data Sources

The application must connect to these six lists:

- Materials
- Suppliers
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

## 5. Application Screens

### 5.1 Dashboard

Purpose:
Provide an overview of the complete construction material management system.

Requirements:
- Display total active materials.
- Display active suppliers.
- Display active construction sites.
- Display pending purchase orders.
- Display pending material requests.
- Display low-stock materials.
- Display recent transactions.
- Display recent purchase orders.
- Display inventory charts.
- Display site information.

### 5.2 Material Inventory

Purpose:
Manage construction material information and monitor available stock.

Requirements:
- Add materials.
- Edit material information.
- Search materials.
- Filter by category.
- Filter by stock status.
- Display opening stock.
- Calculate available stock.
- Display low-stock alerts.
- Display transaction history.

### 5.3 Supplier Management

Purpose:
Maintain supplier information.

Requirements:
- Add suppliers.
- Edit supplier information.
- Search suppliers.
- Filter active and inactive suppliers.
- View supplier details.
- Display related purchase orders.

### 5.4 Purchase Management

Purpose:
Manage material purchase orders.

Requirements:
- Create purchase orders.
- Select active suppliers.
- Select active materials.
- Select active construction sites.
- Update order status.
- Track ordered quantity.
- Track received quantity.
- Record partial receipts.
- Record completed receipts.
- Create Stock In transactions when materials are received.

### 5.5 Material Requests

Purpose:
Manage material requirements submitted by construction sites.

Requirements:
- Create material requests.
- Select active materials.
- Select active construction sites.
- Enter requested quantities.
- Set required dates.
- Track request status.
- Approve requests.
- Reject requests.
- Fulfill approved requests.
- Create Stock Out transactions during fulfillment.

### 5.6 Stock Transactions

Purpose:
Maintain a record of stock movements.

Requirements:
- Record Stock In.
- Record Stock Out.
- Record Stock Return.
- Search transactions.
- Filter by material.
- Filter by site.
- Filter by transaction type.
- Display transaction history.
- Prevent negative inventory.

### 5.7 Site Management

Purpose:
Manage construction site information.

Requirements:
- Add construction sites.
- Edit site information.
- Search sites.
- Filter by project status.
- Display site engineer information.
- View related purchase orders.
- View related material requests.
- View related stock transactions.

### 5.8 Reports

Purpose:
Provide management-level reporting and analytics.

Requirements:
- Inventory reports.
- Stock movement reports.
- Purchase reports.
- Material request reports.
- Supplier reports.
- Construction site reports.
- Date-based filtering.
- Category-based filtering.
- Export options where supported.

## 6. Design Requirements

The application must use a professional and consistent interface.

Required design elements:

- Sidebar navigation.
- Top header.
- KPI cards.
- Data tables.
- Search bars.
- Filter controls.
- Forms.
- Status badges.
- Charts.
- Responsive layouts.

## 7. Functional Requirements

- All six SharePoint Lists must be connected.
- All screens must use the correct data sources.
- Forms must support creating and editing records.
- Search and filtering must work.
- Navigation must work across all screens.
- Calculated inventory values must update based on transactions.
- Related records must be matched using text IDs.
- Errors must be handled appropriately.

## 8. Non-Functional Requirements

- Professional user interface.
- Consistent visual design.
- Easy navigation.
- Reliable data handling.
- Maintainable formulas.
- Appropriate delegation handling.
- Clear validation messages.
- Secure SharePoint permissions.

## 9. Inventory Rules

Available Stock = OpeningStock + StockIn + StockReturn - StockOut

- Stock In increases inventory.
- Stock Out decreases inventory.
- Stock Return increases inventory.
- Stock Out cannot exceed available stock.
- Purchase receipt creates Stock In.
- Request fulfillment creates Stock Out.
- ReceivedQuantity is not counted separately in inventory.

## 10. Application Completion Criteria

The application is considered complete when:

- All eight screens are built.
- All six SharePoint Lists are connected.
- Forms work correctly.
- Search and filters work correctly.
- Purchase workflows work correctly.
- Material request workflows work correctly.
- Stock calculations are accurate.
- Reports display correct information.
- Navigation works across all screens.
- End-to-end testing is successful.
