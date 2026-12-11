
# Inventory Power Fx Formulas

## Purpose
Manage construction materials, search and filter inventory, calculate available stock, and identify low-stock materials.

## Data Sources
- Materials
- StockTransactions

## 1. Screen OnVisible

Property: scrMaterialInventory.OnVisible

```powerfx
Refresh(Materials);
Refresh(StockTransactions)
```

## 2. Materials Gallery

Control: galMaterials

Property: Items

```powerfx
SortByColumns(
    Filter(Materials, IsActive = true),
    "Title",
    SortOrder.Ascending
)
```

## 3. Search Materials

Control: txtSearchMaterial

Property: OnChange

```powerfx
Set(varMaterialSearch, Trim(txtSearchMaterial.Text))
```

Gallery Items:

```powerfx
SortByColumns(
    Filter(
        Materials,
        IsActive = true &&
        (
            IsBlank(txtSearchMaterial.Text) ||
            StartsWith(Title, txtSearchMaterial.Text) ||
            StartsWith(MaterialID, txtSearchMaterial.Text)
        )
    ),
    "Title",
    SortOrder.Ascending
)
```

## 4. Category Filter

Control: cmbCategoryFilter

Property: Items

```powerfx
Choices(Materials.Category)
```

Gallery Items with category filter:

```powerfx
SortByColumns(
    Filter(
        Materials,
        IsActive = true &&
        (
            IsBlank(cmbCategoryFilter.Selected.Value) ||
            Category.Value = cmbCategoryFilter.Selected.Value
        )
    ),
    "Title",
    SortOrder.Ascending
)
```

## 5. Available Stock

Control: lblAvailableStock

Property: Text

```powerfx
With(
    {
        stockIn: Sum(
            Filter(
                StockTransactions,
                MaterialID = ThisItem.MaterialID &&
                TransactionType.Value = "Stock In"
            ),
            Quantity
        ),
        stockOut: Sum(
            Filter(
                StockTransactions,
                MaterialID = ThisItem.MaterialID &&
                TransactionType.Value = "Stock Out"
            ),
            Quantity
        ),
        stockReturn: Sum(
            Filter(
                StockTransactions,
                MaterialID = ThisItem.MaterialID &&
                TransactionType.Value = "Stock Return"
            ),
            Quantity
        )
    },
    Text(
        ThisItem.OpeningStock + stockIn + stockReturn - stockOut,
        "0.##"
    )
)
```

## 6. Inventory Status

Control: lblStockStatus

Property: Text

```powerfx
With(
    {
        availableStock:
            ThisItem.OpeningStock +
            Sum(
                Filter(
                    StockTransactions,
                    MaterialID = ThisItem.MaterialID &&
                    TransactionType.Value = "Stock In"
                ),
                Quantity
            ) +
            Sum(
                Filter(
                    StockTransactions,
                    MaterialID = ThisItem.MaterialID &&
                    TransactionType.Value = "Stock Return"
                ),
                Quantity
            ) -
            Sum(
                Filter(
                    StockTransactions,
                    MaterialID = ThisItem.MaterialID &&
                    TransactionType.Value = "Stock Out"
                ),
                Quantity
            )
    },
    If(
        availableStock <= 0,
        "Out of Stock",
        If(
            availableStock <= ThisItem.ReorderLevel,
            "Low Stock",
            "In Stock"
        )
    )
)
```

## 7. Add Material

Button: btnAddMaterial

Property: OnSelect

```powerfx
Set(varSelectedMaterial, Blank());
NewForm(frmMaterial);
Set(varShowMaterialForm, true)
```

## 8. Edit Material

Button: btnEditMaterial

Property: OnSelect

```powerfx
Set(varSelectedMaterial, galMaterials.Selected);
EditForm(frmMaterial);
Set(varShowMaterialForm, true)
```

## 9. Material Form Properties

Control: frmMaterial

DataSource:

```powerfx
Materials
```

Item:

```powerfx
varSelectedMaterial
```

DefaultMode:

```powerfx
FormMode.New
```

## 10. Save Material

Button: btnSaveMaterial

Property: OnSelect

```powerfx
SubmitForm(frmMaterial)
```

Form OnSuccess:

```powerfx
Refresh(Materials);
Refresh(StockTransactions);
Set(varShowMaterialForm, false);
Set(varSelectedMaterial, Blank());
Notify(
    "Material saved successfully.",
    NotificationType.Success
)
```

Form OnFailure:

```powerfx
Notify(
    "Unable to save material. Please check the entered details.",
    NotificationType.Error
)
```

## 11. Cancel Material Form

Button: btnCancelMaterial

Property: OnSelect

```powerfx
ResetForm(frmMaterial);
Set(varShowMaterialForm, false);
Set(varSelectedMaterial, Blank())
```

## 12. Deactivate Material

Button: btnDeactivateMaterial

Property: OnSelect

```powerfx
If(
    !IsBlank(galMaterials.Selected.MaterialID),
    Patch(
        Materials,
        galMaterials.Selected,
        {
            IsActive: false
        }
    );
    Refresh(Materials);
    Notify(
        "Material deactivated successfully.",
        NotificationType.Success
    )
)
```

## Important Notes

- Do not delete materials that have transaction history.
- Deactivate materials using IsActive = false.
- Do not manually update stock when editing material details.
- Stock changes must be recorded in StockTransactions.
- Test calculated stock against the transaction records.
