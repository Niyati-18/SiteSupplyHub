
# Stock Transactions Screen – SiteSupplyHub

## 1. Screen Overview

Screen Name: scrStockTransactions

Purpose:
The Stock Transactions screen records and monitors every movement of construction materials.

It tracks incoming materials, issued materials, and returned materials to maintain accurate inventory balances.

## 2. Screen Layout

### A. Header
- Screen title: Stock Transactions
- Subtitle: Monitor all material stock movements.
- New Transaction button
- Refresh button

### B. Summary Cards

Display:

1. Total Transactions
   - Total number of recorded transactions.

2. Stock In
   - Total quantity of materials received.

3. Stock Out
   - Total quantity of materials issued.

4. Stock Returns
   - Total quantity of materials returned.

### C. Search and Filters

Provide:
- Search by Transaction ID.
- Search by Material Name.
- Filter by Transaction Type.
- Filter by Construction Site.
- Filter by Transaction Date.

### D. Transaction Table

Display:

- Transaction ID
- Material Name
- Construction Site
- Transaction Type
- Quantity
- Transaction Date
- Reference ID
- Recorded By
- Actions

Actions:
- View Details

### E. New Stock Transaction Form

Fields:

- Material
- Transaction Type
- Quantity
- Construction Site
- Transaction Date
- Reference ID
- Remarks

Buttons:
- Save Transaction
- Cancel

### F. Transaction Details

When a transaction is selected, display:

- Transaction ID
- Material Name
- Material ID
- Transaction Type
- Quantity
- Construction Site
- Transaction Date
- Reference ID
- Recorded By
- Remarks

## 3. Data Sources

SharePoint lists:

- StockTransactions
- Materials
- ConstructionSites
- PurchaseOrders
- MaterialRequests

## 4. Business Logic

- Generate a unique Transaction ID.
- Material is mandatory.
- Quantity must be greater than zero.
- Transaction date is mandatory.
- Automatically capture the user who records the transaction.
- Every transaction must be saved as a separate record.
- Do not overwrite previous transaction records.
- Refresh stock calculations after every successful transaction.

### Stock Calculation Rules

Stock In:
- Increases available stock.
- Used for recording received purchases.

Stock Out:
- Decreases available stock.
- Used for recording issued materials.

Stock Return:
- Increases available stock.
- Used for recording returned usable materials.

Available Stock =
Opening Stock + Total Stock In + Total Stock Return - Total Stock Out

### Validation Rules

- Stock Out cannot exceed available stock.
- Stock Return must reference a valid previous issue.
- Purchase receipt transactions must reference a valid purchase order.
- Material issue transactions must reference an approved material request.
- Cancelled or rejected requests cannot generate issue transactions.
- Prevent duplicate receipt or issue transactions.

## 5. Transaction Types

Use the following transaction types:

- Stock In
- Stock Out
- Stock Return

## 6. User Interface Guidelines

- Use a professional stock-management interface.
- Display transactions in a table.
- Use green for Stock In.
- Use red for Stock Out.
- Use blue for Stock Return.
- Highlight quantities clearly.
- Keep transaction forms simple.

## 7. Functional Requirements

- Record incoming stock.
- Record outgoing stock.
- Record returned materials.
- View transaction history.
- Search and filter transactions.
- Display stock movement summaries.
- Refresh inventory balances.
- Navigate to related purchase orders and material requests.

## 8. Important Rules

- StockTransactions is the central record of stock movements.
- Never manually overwrite available stock.
- Do not delete historical transactions.
- Use correction transactions instead of changing historical quantities.
- Do not update stock directly from purchase or request forms.
- Ensure every stock movement is recorded only once.
