
# Supplier Management Screen – SiteSupplyHub

## 1. Screen Overview

Screen Name: scrSupplierManagement

Purpose:
The Supplier Management screen stores and manages information about suppliers who provide construction materials to the company.

Users can register suppliers, view supplier details, update contact information, and track their purchase history.

## 2. Screen Layout

### A. Header
- Screen title: Supplier Management
- Subtitle: Manage construction material suppliers.
- Add Supplier button
- Refresh button

### B. Summary Cards

Display:

1. Total Suppliers
   - Total registered suppliers.

2. Active Suppliers
   - Suppliers currently available for business.

3. Inactive Suppliers
   - Suppliers marked as inactive.

4. Total Purchase Orders
   - Number of purchase orders associated with suppliers.

### C. Search and Filters

Provide:
- Search by supplier name.
- Search by contact person.
- Filter by supplier status.
- Filter by location.
- Sort alphabetically.

### D. Supplier Table

Display:

- Supplier ID
- Supplier Name
- Contact Person
- Phone Number
- Email Address
- Location
- Supplier Status
- Actions

Actions:
- View Details
- Edit
- Delete (only when permitted)

### E. Add Supplier Form

Fields:

- Supplier Name
- Contact Person
- Phone Number
- Email Address
- Address
- City
- Supplier Status

Buttons:
- Save
- Cancel

### F. Supplier Details

When a supplier is selected, display:

- Supplier ID
- Supplier Name
- Contact Person
- Phone Number
- Email Address
- Complete Address
- Supplier Status
- Total Purchase Orders
- Recent Purchase History

## 3. Data Source

SharePoint list:
Suppliers

Related SharePoint list:
PurchaseOrders

## 4. Business Logic

- Generate a unique Supplier ID for every supplier.
- Supplier name is mandatory.
- Phone number and email should be validated.
- Supplier status must be Active or Inactive.
- Only active suppliers should be selectable for new purchase orders.
- Existing purchase history must remain available when supplier information is edited.
- Prevent deletion of suppliers linked to existing purchase orders.
- Refresh supplier information after updates.

## 5. Supplier Status

- Active: Supplier can be selected for new purchases.
- Inactive: Supplier cannot be selected for new purchases.

## 6. User Interface Guidelines

- Use a professional supplier-management interface.
- Display supplier records in a clean table.
- Use clear status indicators.
- Use blue for general information.
- Use green for Active suppliers.
- Use grey for Inactive suppliers.
- Keep forms simple and easy to use.

## 7. Functional Requirements

- Add suppliers.
- Edit supplier information.
- Search suppliers.
- Filter suppliers.
- View supplier details.
- Display supplier purchase history.
- Prevent deletion of suppliers with linked purchase records.
- Refresh supplier records.

## 8. Important Rules

- Use the existing Suppliers and PurchaseOrders lists.
- Do not create unnecessary supplier-related lists.
- Do not allow inactive suppliers in new purchase orders.
- Maintain supplier relationships using Supplier ID.
- Do not hardcode supplier records.
