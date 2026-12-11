
# Screen: Stock Transactions

## Screen Name
scrStockTransactions

## Purpose
Record and monitor all material stock movements.

This screen maintains the transaction history used to calculate available inventory.

Users should be able to view Stock In, Stock Out, and Stock Return transactions and record permitted stock movements.

## Connected SharePoint Lists

1. StockTransactions
2. Materials
3. ConstructionSites

## SharePoint Schema

### StockTransactions

| Column | SharePoint Type |
|---|---|
| Title | Single line of text |
| TransactionID | Single line of text |
| MaterialID | Single line of text |
| SiteID | Single line of text |
| TransactionType | Choice |
| Quantity | Number |
| TransactionDate | Date only |

TransactionType choices:
- Stock In
- Stock Out
- Stock Return

### Related Lists

Materials:
- MaterialID
- Title
- Unit
- OpeningStock
- ReorderLevel
- IsActive

ConstructionSites:
- SiteID
- Title
- ProjectStatus

## Screen Layout

### 1. Header

Display:
- Title: Stock Transactions
- Subtitle: Monitor and record material stock movements.
- Add Transaction button
- Refresh button

### 2. Summary Cards

**Total Transactions**
Count all stock transaction records.

**Stock In**
Sum Quantity where TransactionType = Stock In.

**Stock Out**
Sum Quantity where TransactionType = Stock Out.

**Stock Return**
Sum Quantity where TransactionType = Stock Return.

### 3. Search and Filter Section

Provide:
- Search by TransactionID.
- Search by MaterialID.
- Material filter.
- Site filter.
- Transaction Type filter.
- Transaction Date filter.

### 4. Transaction Table

Display:

| Column | Source |
|---|---|
| Transaction ID | TransactionID |
| Material | MaterialID matched with Materials |
| Site | SiteID matched with ConstructionSites |
| Transaction Type | TransactionType |
| Quantity | Quantity |
| Transaction Date | TransactionDate |

Display transactions in descending TransactionDate order.

Each row should provide:
- View Details

Do not provide direct editing or deletion of historical stock movements unless an authorized correction workflow is implemented.

### 5. Add Transaction Form

Fields:
- TransactionID
- MaterialID
- SiteID
- TransactionType
- Quantity
- TransactionDate

Form behavior:
- Generate a unique TransactionID.
- Material dropdown should display active materials.
- Site dropdown should display active sites.
- SiteID may be blank for central inventory transactions.
- TransactionDate defaults to Today().

Validation:
- TransactionID must be unique.
- MaterialID is required.
- TransactionType is required.
- Quantity must be greater than zero.
- TransactionDate is required.
- Stock Out must not exceed available stock.
- Stock Return must be validated against the applicable business process.

### 6. Transaction Details Panel

Display:
- TransactionID
- Material name
- MaterialID
- Site name, if available
- SiteID, if available
- TransactionType
- Quantity
- TransactionDate

Do not display ReferenceID, Remarks, or RecordedBy because these fields are not part of the finalized list.

## Stock Calculation Rules

Available Stock =
OpeningStock
+ Total Stock In
+ Total Stock Return
- Total Stock Out

Rules:
- Stock In adds quantity.
- Stock Out subtracts quantity.
- Stock Return adds quantity.

Use TransactionType.Value to identify the transaction type.

For overall material inventory, include transactions across all sites, including blank SiteID transactions.

For site-specific reporting, calculate transaction movements using both MaterialID and SiteID. Do not assume that OpeningStock is divided among individual sites because the Materials list stores only one OpeningStock value per material.

### Stock Validation

1. Quantity must always be greater than zero.
2. Stock Out must not cause negative inventory.
3. Only active materials can be selected for new transactions.
4. Only active sites can be selected when a site is specified.
5. Historical transactions must remain available.
6. Do not count PurchaseOrders.ReceivedQuantity separately when calculating stock.
7. Every actual receipt must be represented by Stock In.
8. Every actual issue must be represented by Stock Out.
9. Returns must be represented by Stock Return.

## Transaction Creation Rules

Stock In:
- Can be recorded for received materials.
- Increase available stock.

Stock Out:
- Can be recorded for material issued to a construction site.
- Decrease available stock.
- Validate available quantity before saving.

Stock Return:
- Can be recorded for materials returned to inventory.
- Increase available stock.
- Must represent an actual return.

Purchase order receipts and fulfilled material requests should create their corresponding stock transactions through their respective screens. Avoid creating duplicate transactions manually.

## Power Apps Data Requirements

SharePoint data sources:
- StockTransactions
- Materials
- ConstructionSites

Recommended collections:
- colStockTransactions
- colMaterials
- colSites

Use exact SharePoint column names.

Use TransactionType.Value when reading the Choice column.

Match records using MaterialID and SiteID.

Refresh the transaction and material data after saving a transaction.

## Navigation

- Dashboard - scrDashboard
- Material Inventory - scrMaterialInventory
- Supplier Management - scrSupplierManagement
- Purchase Management - scrPurchaseManagement
- Material Requests - scrMaterialRequests
- Site Management - scrSiteManagement
- Reports - scrReports

## UI Design Guidelines

- Clean transaction-management interface.
- Use distinct visual badges for Stock In, Stock Out, and Stock Return.
- Show summary cards at the top.
- Use a searchable transaction table.
- Keep the transaction form simple.
- Display quantity and date clearly.
- Confirm important actions before saving.

## Expected Result

Users should be able to record and review stock movements while maintaining an accurate transaction-based inventory balance.
