
# Screen: Supplier Management

## Screen Name
scrSupplierManagement

## Purpose
Manage supplier information, monitor supplier status, and view purchase orders associated with each supplier.

## Connected SharePoint Lists
1. Suppliers
2. PurchaseOrders

## SharePoint Schema

### Suppliers

| Column | SharePoint Type |
|---|---|
| Title | Single line of text |
| SupplierID | Single line of text |
| ContactPerson | Single line of text |
| PhoneNumber | Single line of text |
| Email | Single line of text |
| Address | Multiple lines of text |
| City | Single line of text |
| SupplierStatus | Choice |

SupplierStatus choices:
- Active
- Inactive

### PurchaseOrders

Use these columns when displaying supplier purchase history:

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

## Screen Layout

### 1. Header
Display:
- Title: Supplier Management
- Subtitle: Manage supplier details and purchase relationships.
- Add Supplier button
- Refresh button

### 2. Summary Cards

Display:

**Total Suppliers**
Count all supplier records.

**Active Suppliers**
Count suppliers where SupplierStatus = Active.

**Inactive Suppliers**
Count suppliers where SupplierStatus = Inactive.

**Total Purchase Orders**
Count purchase orders associated with all suppliers.

### 3. Search and Filters

Provide:
- Search by supplier name, SupplierID, contact person, or city.
- Supplier Status filter: All, Active, Inactive.
- City filter.

### 4. Supplier Table

Display:

| Column | Source |
|---|---|
| Supplier ID | SupplierID |
| Supplier Name | Title |
| Contact Person | ContactPerson |
| Phone Number | PhoneNumber |
| Email | Email |
| City | City |
| Supplier Status | SupplierStatus |

Each row should provide:
- View Details
- Edit Supplier

### 5. Add Supplier Form

Fields:
- Supplier Name (Title)
- SupplierID
- ContactPerson
- PhoneNumber
- Email
- Address
- City
- SupplierStatus

Default SupplierStatus: Active.

Validation:
- Supplier Name is required.
- SupplierID is required and unique.
- ContactPerson is required.
- PhoneNumber is required.
- Address is required.
- City is required.
- Email is optional but must be valid when entered.

### 6. Edit Supplier Form

Allow editing:
- Title
- ContactPerson
- PhoneNumber
- Email
- Address
- City
- SupplierStatus

SupplierID should remain unchanged after creation.

### 7. Supplier Details Panel

Display:
- Supplier Name
- SupplierID
- ContactPerson
- PhoneNumber
- Email
- Address
- City
- SupplierStatus

Also display purchase order history.

Purchase history columns:
- PurchaseOrderID
- MaterialID
- SiteID
- OrderedQuantity
- ReceivedQuantity
- OrderDate
- OrderStatus

Filter PurchaseOrders using SupplierID.

## Business Rules

1. SupplierID must be unique.
2. Only Active suppliers can be selected when creating new purchase orders.
3. Inactive suppliers must remain visible in historical purchase records.
4. Do not delete suppliers with existing purchase orders.
5. SupplierID is a text field, not a Lookup column.
6. Do not create additional supplier fields that are not in the SharePoint schema.

## Navigation

- Dashboard - scrDashboard
- Material Inventory - scrMaterialInventory
- Purchase Management - scrPurchaseManagement
- Material Requests - scrMaterialRequests
- Stock Transactions - scrStockTransactions
- Site Management - scrSiteManagement
- Reports - scrReports

## Power Apps Data Requirements

SharePoint data sources:
- Suppliers
- PurchaseOrders

Recommended collections:
- colSuppliers
- colPurchaseOrders

Use SupplierStatus.Value when reading the Choice column.

Use SupplierID to match supplier records with PurchaseOrders.SupplierID.

Refresh both data sources after adding or updating a supplier.

## UI Design Guidelines

- Professional supplier-management interface.
- Clean table layout.
- Search and filter controls above the table.
- Status badges for Active and Inactive.
- Supplier details in a side panel or separate details screen.
- Simple, well-organized forms.
- Consistent typography, spacing, and colors.

## Expected Result

Users should be able to manage suppliers, update supplier information, monitor active status, and view the purchase history associated with each supplier.

