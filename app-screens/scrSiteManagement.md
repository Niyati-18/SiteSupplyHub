
# Screen: Site Management

## Screen Name
scrSiteManagement

## Purpose
Manage construction site information and monitor the status of construction projects.

Users should be able to add sites, update site information, view assigned site engineers, and monitor related purchase orders, material requests, and stock transactions.

## Connected SharePoint Lists

1. ConstructionSites
2. PurchaseOrders
3. MaterialRequests
4. StockTransactions

## SharePoint Schema

### ConstructionSites

| Column | SharePoint Type |
|---|---|
| Title | Single line of text |
| SiteID | Single line of text |
| Location | Multiple lines of text |
| SiteEngineer | Single line of text |
| SiteEngineerEmail | Single line of text |
| StartDate | Date only |
| ExpectedCompletionDate | Date only |
| ProjectStatus | Choice |

ProjectStatus choices:
- Active
- Completed
- On Hold
- Cancelled

### Related Lists

PurchaseOrders:
- PurchaseOrderID
- SupplierID
- MaterialID
- SiteID
- OrderedQuantity
- ReceivedQuantity
- OrderStatus

MaterialRequests:
- RequestID
- MaterialID
- SiteID
- RequestedQuantity
- RequestedBy
- RequestStatus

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
- Title: Site Management
- Subtitle: Manage construction sites and monitor project progress.
- Add Site button
- Refresh button

### 2. Summary Cards

**Total Sites**
Count all construction sites.

**Active Sites**
Count sites where ProjectStatus = Active.

**Completed Sites**
Count sites where ProjectStatus = Completed.

**On Hold Sites**
Count sites where ProjectStatus = On Hold.

### 3. Search and Filters

Provide:
- Search by Site Name.
- Search by SiteID.
- Search by Location.
- Search by Site Engineer.
- Project Status filter.

### 4. Construction Sites Table

Display:

| Column | Source |
|---|---|
| Site ID | SiteID |
| Site Name | Title |
| Location | Location |
| Site Engineer | SiteEngineer |
| Engineer Email | SiteEngineerEmail |
| Start Date | StartDate |
| Expected Completion | ExpectedCompletionDate |
| Project Status | ProjectStatus |

Each row should provide:
- View Details
- Edit Site

### 5. Add Site Form

Fields:
- Site Name (Title)
- SiteID
- Location
- SiteEngineer
- SiteEngineerEmail
- StartDate
- ExpectedCompletionDate
- ProjectStatus

Default ProjectStatus = Active.

Validation:
- Site Name is required.
- SiteID is required and unique.
- Location is required.
- SiteEngineer is required.
- StartDate is required.
- ExpectedCompletionDate must not be earlier than StartDate.
- SiteEngineerEmail is optional but must be valid when entered.

### 6. Edit Site Form

Allow editing:
- Title
- Location
- SiteEngineer
- SiteEngineerEmail
- StartDate
- ExpectedCompletionDate
- ProjectStatus

SiteID should remain unchanged after creation.

### 7. Site Details Panel

Display:
- Site Name
- SiteID
- Location
- SiteEngineer
- SiteEngineerEmail
- StartDate
- ExpectedCompletionDate
- ProjectStatus

Also display related records.

#### Purchase Orders

Filter PurchaseOrders using SiteID.

Display:
- PurchaseOrderID
- SupplierID
- MaterialID
- OrderedQuantity
- ReceivedQuantity
- OrderStatus

#### Material Requests

Filter MaterialRequests using SiteID.

Display:
- RequestID
- MaterialID
- RequestedQuantity
- RequestedBy
- RequestStatus

#### Stock Transactions

Filter StockTransactions using SiteID.

Display:
- TransactionID
- MaterialID
- TransactionType
- Quantity
- TransactionDate

## Business Rules

1. SiteID must be unique.
2. Only Active sites should be selectable for new operational records.
3. Completed, On Hold, or Cancelled sites must remain visible in historical records.
4. Do not delete sites with related purchase orders, requests, or stock transactions.
5. SiteID is a text column, not a Lookup column.
6. Do not assume additional columns beyond the finalized schema.

## Navigation

- Dashboard - scrDashboard
- Material Inventory - scrMaterialInventory
- Supplier Management - scrSupplierManagement
- Purchase Management - scrPurchaseManagement
- Material Requests - scrMaterialRequests
- Stock Transactions - scrStockTransactions
- Reports - scrReports

## Power Apps Data Requirements

SharePoint data sources:
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

Recommended collections:
- colSites
- colPurchaseOrders
- colMaterialRequests
- colStockTransactions

Use ProjectStatus.Value when reading the Choice column.

Match related records using SiteID.

Refresh related data when a site is added or updated.

## UI Design Guidelines

- Professional construction project-management interface.
- Use a table-style site listing.
- Display project status with clear badges.
- Use a clean form for adding and editing sites.
- Show related records in organized sections or tabs.
- Use readable date formats.
- Maintain consistent spacing and typography.

## Expected Result

Users should be able to manage construction site details and monitor the purchase orders, material requests, and stock movements associated with each site.
