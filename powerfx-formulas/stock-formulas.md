
# Stock Transaction Power Fx Formulas

## Purpose
Record stock received, stock issued, and returned materials while maintaining accurate inventory calculations.

## Data Sources
- StockTransactions
- Materials
- ConstructionSites

## 1. Screen OnVisible

Property: scrStockTransactions.OnVisible

```powerfx
Refresh(StockTransactions);
Refresh(Materials);
Refresh(ConstructionSites)
```

## 2. Stock Transactions Gallery

Control: galStockTransactions

Property: Items

```powerfx
SortByColumns(
    StockTransactions,
    "TransactionDate",
    SortOrder.Descending
)
```

## 3. Search Transactions

Control: txtSearchTransaction

Property: Items

```powerfx
Filter(
    StockTransactions,
    IsBlank(txtSearchTransaction.Text) ||
    StartsWith(TransactionID, txtSearchTransaction.Text) ||
    StartsWith(MaterialID, txtSearchTransaction.Text) ||
    StartsWith(SiteID, txtSearchTransaction.Text)
)
```

## 4. Transaction Type Dropdown

Control: cmbTransactionType

Property: Items

```powerfx
Choices(StockTransactions.TransactionType)
```

## 5. Material Dropdown

Control: cmbStockMaterial

Property: Items

```powerfx
Filter(
    Materials,
    IsActive = true
)
```

## 6. Site Dropdown

Control: cmbStockSite

Property: Items

```powerfx
Filter(
    ConstructionSites,
    ProjectStatus.Value = "Active"
)
```

SiteID is optional for StockTransactions.
Allow a blank site when recording a global stock adjustment or transaction.

## 7. Calculate Available Stock

Property: lblAvailableStock.Text

```powerfx
With(
    {
        selectedMaterial: cmbStockMaterial.Selected
    },
    If(
        IsBlank(selectedMaterial.MaterialID),
        "Select a material",
        Text(
            selectedMaterial.OpeningStock +
            Sum(
                Filter(
                    StockTransactions,
                    MaterialID = selectedMaterial.MaterialID &&
                    TransactionType.Value = "Stock In"
                ),
                Quantity
            ) +
            Sum(
                Filter(
                    StockTransactions,
                    MaterialID = selectedMaterial.MaterialID &&
                    TransactionType.Value = "Stock Return"
                ),
                Quantity
            ) -
            Sum(
                Filter(
                    StockTransactions,
                    MaterialID = selectedMaterial.MaterialID &&
                    TransactionType.Value = "Stock Out"
                ),
                Quantity
            ),
            "0.##"
        )
    )
)
```

## 8. Add Stock Transaction

Button: btnAddTransaction

Property: OnSelect

```powerfx
Set(varSelectedTransaction, Blank());
NewForm(frmStockTransaction);
Set(varShowTransactionForm, true)
```

## 9. Save Stock Transaction

Button: btnSaveTransaction

Property: OnSelect

```powerfx
If(
    IsBlank(cmbStockMaterial.Selected.MaterialID) ||
    IsBlank(cmbTransactionType.Selected.Value) ||
    Value(txtTransactionQuantity.Text) <= 0,
    Notify(
        "Please enter valid transaction details.",
        NotificationType.Error
    ),
    If(
        cmbTransactionType.Selected.Value = "Stock Out" &&
        Value(txtTransactionQuantity.Text) >
        Value(lblAvailableStock.Text),
        Notify(
            "Insufficient stock. Stock Out cannot exceed available stock.",
            NotificationType.Error
        ),
        SubmitForm(frmStockTransaction)
    )
)
```

## 10. Stock Transaction Form

Control: frmStockTransaction

DataSource:

```powerfx
StockTransactions
```

Item:

```powerfx
varSelectedTransaction
```

## 11. Form OnSuccess

```powerfx
Refresh(StockTransactions);
Refresh(Materials);
Set(varShowTransactionForm, false);
Set(varSelectedTransaction, Blank());
Notify(
    "Stock transaction recorded successfully.",
    NotificationType.Success
)
```

## 12. Form OnFailure

```powerfx
Notify(
    "Unable to record stock transaction.",
    NotificationType.Error
)
```

## 13. Cancel Transaction

Button: btnCancelTransaction

Property: OnSelect

```powerfx
ResetForm(frmStockTransaction);
Set(varShowTransactionForm, false);
Set(varSelectedTransaction, Blank())
```

## 14. Transaction Status Labels

Stock In:

```powerfx
If(
    ThisItem.TransactionType.Value = "Stock In",
    "Stock Received",
    ""
)
```

Stock Out:

```powerfx
If(
    ThisItem.TransactionType.Value = "Stock Out",
    "Stock Issued",
    ""
)
```

Stock Return:

```powerfx
If(
    ThisItem.TransactionType.Value = "Stock Return",
    "Stock Returned",
    ""
)
```

## Important Notes

- Quantity must always be greater than zero.
- Stock Out cannot exceed available stock.
- Stock In increases available stock.
- Stock Out decreases available stock.
- Stock Return increases available stock.
- OpeningStock is stored in Materials.
- Do not update OpeningStock for normal transactions.
- StockTransactions does not contain ReferenceID, Remarks, or RecordedBy.
- Stock calculations must include transactions with blank SiteID.
- Validate stock again at the time of saving to prevent concurrent users from issuing more stock than is available.
