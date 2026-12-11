
# Material Inventory Screen – SiteSupplyHub

## 1. Screen Overview

Screen Name: scrMaterialInventory

Purpose:
The Material Inventory screen manages all construction materials registered in the system.

Users can add new materials, view available quantities, update material information, search materials, and identify low-stock items.

## 2. Screen Layout

### A. Header
- Screen title: Material Inventory
- Subtitle: Manage construction materials and stock availability.
- Add Material button
- Refresh button

### B. Summary Cards

Display:

1. Total Materials
   - Total number of registered materials.

2. Available Materials
   - Materials with available stock greater than zero.

3. Low Stock
   - Materials at or below their reorder level.

4. Out of Stock
   - Materials with zero available quantity.

### C. Search and Filters

Provide:
- Search by material name.
- Filter by material category.
- Filter by stock status.
- Sort by material name.
- Sort by available quantity.

### D. Material Inventory Table

Display these columns:

- Material ID
- Material Name
- Category
- Unit
- Available Quantity
- Reorder Level
- Unit Price
- Stock Status
- Actions

Actions:
- View Details
- Edit
- Delete (only when permitted)

### E. Add Material Form

Fields:

- Material Name
- Material Category
- Unit of Measurement
- Reorder Level
- Unit Price
- Description

Buttons:
- Save
- Cancel

### F. Material Details

When a material is selected, display:

- Material ID
- Material Name
- Category
- Unit
- Available Quantity
- Reorder Level
- Unit Price
- Description
- Stock Status
- Recent Stock Transactions

## 3. Data Source

SharePoint list:
Materials

Stock availability must be calculated using:
StockTransactions

## 4. Business Logic

- Generate a unique Material ID for every material.
- Material names must be required.
- Category and unit must be selected from predefined choices.
- Reorder level cannot be negative.
- Unit price cannot be negative.
- Available quantity must be calculated from stock transactions.
- Do not allow users to directly overwrite calculated stock quantities.
- Identify low-stock materials automatically.
- Prevent deletion of materials that have existing transaction records.
- Refresh inventory information after every stock transaction.

## 5. Stock Status Rules

- In Stock: Available quantity is greater than reorder level.
- Low Stock: Available quantity is greater than zero but less than or equal to reorder level.
- Out of Stock: Available quantity equals zero.

## 6. User Interface Guidelines

- Use a professional inventory-management layout.
- Display materials in a clean table-like structure.
- Use clear category labels.
- Use green for In Stock.
- Use orange for Low Stock.
- Use red for Out of Stock.
- Use consistent buttons and form layouts.
- Keep search and filters easily accessible.

## 7. Functional Requirements

- Add new materials.
- Edit material details.
- Search and filter inventory.
- View individual material details.
- Display calculated stock quantities.
- Display low-stock alerts.
- Navigate to related stock transactions.
- Refresh inventory data.

## 8. Important Rules

- Use the existing Materials and StockTransactions lists.
- Do not create duplicate material records.
- Do not store manually calculated stock balances.
- Do not hardcode material quantities.
- Maintain accurate stock calculations.
