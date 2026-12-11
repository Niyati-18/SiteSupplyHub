
# Screen: Material Inventory

## Screen Name
scrMaterialInventory

## Purpose
The Material Inventory screen manages all construction materials and displays their current available stock.

Users should be able to:
- View all materials.
- Search and filter materials.
- Add new materials.
- Edit existing material details.
- View available stock.
- Identify low-stock and out-of-stock materials.
- Review stock movement history.

Available stock must be calculated dynamically using the StockTransactions list. Users must not manually edit stock balances.

## Connected SharePoint Lists

### 1. Materials

Use the following columns:

| Column Name | SharePoint Type |
|---|---|
| Title | Single line of text |
| MaterialID | Single line of text |
| Category | Choice |
| Unit | Choice |
| OpeningStock | Number |
| ReorderLevel | Number |
| UnitPrice | Currency |
| IsActive | Yes/No |

### 2. StockTransactions

Use the following columns:

| Column Name | SharePoint Type |
|---|---|
| Title | Single line of text |
| TransactionID | Single line of text |
| MaterialID | Single line of text |
| SiteID | Single line of text |
| TransactionType | Choice |
| Quantity | Number |
| TransactionDate | Date only |

Do not assume additional columns or Lookup relationships.

## Screen Layout

### 1. Header Section

Display:
- Screen title: "Material Inventory"
- Subtitle: "Manage construction materials and monitor stock availability."
- Add Material button.
- Refresh button.

### 2. Inventory Summary Cards

Display four KPI cards.

#### Card 1: Total Materials
- Count materials where IsActive = true.

#### Card 2: Total Available Stock
- Calculate the total available stock across active materials.
- Use OpeningStock and StockTransactions.

#### Card 3: Low Stock Items
- Count active materials where available stock is greater than zero and less than or equal to ReorderLevel.

#### Card 4: Out of Stock
- Count active materials where available stock equals zero.

### 3. Search and Filter Section

Provide:
- Search input for Material Name or MaterialID.
- Category dropdown.
- Stock Status dropdown.
- Active/Inactive filter.

Category choices:
- Cement
- Steel
- Bricks and Blocks
- Sand and Aggregate
- Concrete
- Tiles and Flooring
- Paint and Finishing
- Electrical
- Plumbing
- Other

Stock Status choices:
- All
- In Stock
- Low Stock
- Out of Stock

### 4. Material Inventory Table

Display materials in a clean table-style layout.

Columns:

| Display Name | Source |
|---|---|
| Material ID | MaterialID |
| Material Name | Title |
| Category | Category |
| Unit | Unit |
| Available Stock | Calculated value |
| Reorder Level | ReorderLevel |
| Unit Price | UnitPrice |
| Stock Status | Calculated value |
| Active Status | IsActive |

Do not display a Description column because it does not exist in the Materials list.

Each row should provide:
- View Details
- Edit Material

### 5. Add Material Form

When the user selects "Add Material", open a form.

Fields:
- Material Name (Title)
- MaterialID
- Category
- Unit
- OpeningStock
- ReorderLevel
- UnitPrice
- IsActive

Default:
- IsActive = true.

Validation:
- Material Name is required.
- MaterialID is required and must be unique.
- Category is required.
- Unit is required.
- OpeningStock must be zero or greater.
- ReorderLevel must be zero or greater.
- UnitPrice must be zero or greater.

Do not add a CurrentStock or Description field.

### 6. Edit Material Form

Allow users to edit:
- Material Name
- Category
- Unit
- ReorderLevel
- UnitPrice
- IsActive

MaterialID should remain unchanged after creation to preserve transaction history.

OpeningStock should not be casually edited after transactions have been recorded. Any correction must be handled carefully to avoid incorrect inventory balances.

### 7. Material Details Panel

When a material is selected, display:

- Material Name
- MaterialID
- Category
- Unit
- OpeningStock
- Available Stock
- ReorderLevel
- UnitPrice
- Active Status
- Stock Status

Also show its recent stock transactions.

Transaction history columns:
- TransactionID
- SiteID
- TransactionType
- Quantity
- TransactionDate

Sort transactions by TransactionDate in descending order.

## Stock Calculation Rules

Calculate available stock for each MaterialID using:

Available Stock =
OpeningStock
+ Total Stock In
+ Total Stock Return
- Total Stock Out

Transaction rules:

- Stock In increases available stock.
- Stock Out decreases available stock.
- Stock Return increases available stock.

Use StockTransactions.TransactionType.Value to identify the transaction type.

Only include transactions matching the selected MaterialID.

For overall inventory, aggregate the material's transactions across all sites, including transactions where SiteID is blank.

Do not calculate stock by adding PurchaseOrders.ReceivedQuantity because received quantities must already be recorded as Stock In transactions. Counting both would double-count stock.

### Stock Status Rules

| Condition | Status |
|---|---|
| Available Stock = 0 | Out of Stock |
| Available Stock > 0 and Available Stock <= ReorderLevel | Low Stock |
| Available Stock > ReorderLevel | In Stock |

### Stock Validation

- Available stock must not become negative.
- Stock Out quantity must not exceed available stock.
- Transaction quantity must always be greater than zero.
- Inactive materials should not be selectable for new transactions.
- Historical transactions must remain available even if a material becomes inactive.

## Navigation

Provide navigation to:
- Dashboard - scrDashboard
- Supplier Management - scrSupplierManagement
- Purchase Management - scrPurchaseManagement
- Material Requests - scrMaterialRequests
- Stock Transactions - scrStockTransactions
- Site Management - scrSiteManagement
- Reports - scrReports

## Power Apps Data Requirements

Use these SharePoint data sources:
- Materials
- StockTransactions

Recommended collections:
- colMaterials
- colStockTransactions

Refresh both data sources when the screen loads or after a material or stock transaction is saved.

Use exact SharePoint column names and correct data types.

For Choice columns, use `.Value` when reading their selected values and the appropriate Choice record when writing data.

MaterialID is a text column, not a Lookup column. Match records using MaterialID.

## UI Design Guidelines

- Use a professional inventory-management layout.
- Use a table-style material listing.
- Keep KPI cards at the top.
- Use clear stock status badges.
- Use a right-side details panel or a clean details screen.
- Use consistent spacing and typography.
- Use appropriate icons for materials, stock, alerts and editing.
- Keep forms simple and easy to use.
- Ensure the screen works on different screen sizes.

## Expected Result

The final Material Inventory screen should allow users to manage materials and monitor their actual available stock.

All material information must come from the Materials list, and all stock movements must come from StockTransactions.

The screen must not depend on nonexistent columns such as CurrentStock or Description.
