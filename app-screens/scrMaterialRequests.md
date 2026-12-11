
# Screen: Material Requests

## Screen Name
scrMaterialRequests

## Purpose
Manage construction material requests raised by site engineers or authorized users.

Users should be able to create requests, review pending requests, approve or reject requests, and mark requests as fulfilled.

## Connected SharePoint Lists

1. MaterialRequests
2. Materials
3. ConstructionSites
4. StockTransactions

## SharePoint Schema

### MaterialRequests

| Column | SharePoint Type |
|---|---|
| Title | Single line of text |
| RequestID | Single line of text |
| MaterialID | Single line of text |
| SiteID | Single line of text |
| RequestedQuantity | Number |
| RequestDate | Date only |
| RequiredDate | Date only |
| RequestedBy | Single line of text |
| RequestStatus | Choice |

RequestStatus choices:
- Pending
- Approved
- Rejected
- Fulfilled
- Cancelled

### Related Lists

Materials:
- MaterialID
- Title
- Unit
- IsActive
- ReorderLevel
- OpeningStock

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
- Title: Material Requests
- Subtitle: Manage and track construction material requirements.
- Create Request button
- Refresh button

### 2. Summary Cards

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

### 3. Search and Filters

Provide:
- Search by RequestID.
- Search by MaterialID.
- Search by RequestedBy.
- Site filter.
- Request Status filter.
- Request Date filter.

### 4. Material Request Table

Display:

| Column | Source |
|---|---|
| Request ID | RequestID |
| Material | MaterialID matched with Materials |
| Site | SiteID matched with ConstructionSites |
| Requested Quantity | RequestedQuantity |
| Request Date | RequestDate |
| Required Date | RequiredDate |
| Requested By | RequestedBy |
| Request Status | RequestStatus |

Each row should provide:
- View Details
- Edit Request
- Approve
- Reject
- Fulfill

Only show actions appropriate to the current request status and user permissions.

### 5. Create Request Form

Fields:
- RequestID
- MaterialID
- SiteID
- RequestedQuantity
- RequestDate
- RequiredDate
- RequestedBy
- RequestStatus

Form behavior:
- Material dropdown displays only active materials.
- Site dropdown displays only active construction sites.
- Default RequestDate = Today().
- Default RequestStatus = Pending.
- RequestedBy can be populated from the current user's profile where appropriate.

Validation:
- RequestID must be unique.
- MaterialID is required.
- SiteID is required.
- RequestedQuantity must be greater than zero.
- RequestDate is required.
- RequiredDate must not be earlier than RequestDate.
- RequestedBy is required.

### 6. Request Details Panel

Display:
- RequestID
- Material name and MaterialID
- Site name and SiteID
- RequestedQuantity
- RequestDate
- RequiredDate
- RequestedBy
- RequestStatus

Do not display ApprovedBy, ApprovalDate, or ManagerComments because these columns are not part of the finalized SharePoint list.

### 7. Approve and Reject Actions

For Pending requests:

Approve:
- Update RequestStatus to Approved.

Reject:
- Update RequestStatus to Rejected.

Do not create stock transactions when approving or rejecting a request.

### 8. Fulfill Request Action

Only approved requests can be fulfilled.

Before fulfillment:
1. Calculate available stock for the requested MaterialID.
2. Validate that sufficient stock is available.
3. Confirm that the quantity to issue does not exceed available stock.

When fulfilled:
1. Create a StockTransactions record.
2. Generate a unique TransactionID.
3. Set MaterialID from the request.
4. Set SiteID from the request.
5. Set TransactionType = Stock Out.
6. Set Quantity = RequestedQuantity.
7. Set TransactionDate = Today() or the selected issue date.
8. Update RequestStatus to Fulfilled.

Prevent duplicate fulfillment and duplicate stock transactions.

## Business Rules

1. RequestID must be unique.
2. Only active materials and active sites can be selected for new requests.
3. RequestedQuantity must be greater than zero.
4. Only Pending requests can be approved or rejected.
5. Only Approved requests can be fulfilled.
6. Rejected and Cancelled requests cannot be fulfilled.
7. Fulfillment must create a Stock Out transaction.
8. Stock must not become negative.
9. Approval and rejection must not change inventory.
10. Do not use fields that are not in the MaterialRequests schema.
11. MaterialID and SiteID are text fields, not Lookup columns.

## Navigation

- Dashboard - scrDashboard
- Material Inventory - scrMaterialInventory
- Supplier Management - scrSupplierManagement
- Purchase Management - scrPurchaseManagement
- Stock Transactions - scrStockTransactions
- Site Management - scrSiteManagement
- Reports - scrReports

## Power Apps Data Requirements

SharePoint data sources:
- MaterialRequests
- Materials
- ConstructionSites
- StockTransactions

Recommended collections:
- colMaterialRequests
- colMaterials
- colSites
- colStockTransactions

Use RequestStatus.Value, ProjectStatus.Value, and Choice column syntax where appropriate.

Match related data using MaterialID and SiteID.

## UI Design Guidelines

- Professional request-management interface.
- Clear request status badges.
- Pending requests should be easy to identify.
- Simple request creation form.
- Confirmation before approval, rejection, or fulfillment.
- Clear validation messages.
- Table-style layout with search and filters.

## Expected Result

Users should be able to raise material requests, approve or reject them, and fulfill approved requests through validated Stock Out transactions.
