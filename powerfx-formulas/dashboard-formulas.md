
# Dashboard Power Fx Formulas

## Purpose
The dashboard provides a summary of inventory, suppliers, construction sites, purchase orders, and material requests.

## Data Sources
- Materials
- Suppliers
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

## 1. Screen OnVisible

Property: scrDashboard.OnVisible

```powerfx
Refresh(Materials);
Refresh(Suppliers);
Refresh(ConstructionSites);
Refresh(PurchaseOrders);
Refresh(MaterialRequests);
Refresh(StockTransactions)
```

## 2. Total Active Materials

Control: lblTotalMaterials

Property: Text

```powerfx
CountRows(Filter(Materials, IsActive = true))
```

## 3. Total Active Suppliers

Control: lblTotalSuppliers

Property: Text

```powerfx
CountRows(Filter(Suppliers, SupplierStatus.Value = "Active"))
```

## 4. Active Construction Sites

Control: lblActiveSites

Property: Text

```powerfx
CountRows(Filter(ConstructionSites, ProjectStatus.Value = "Active"))
```

## 5. Pending Purchase Orders

Control: lblPendingOrders

Property: Text

```powerfx
CountRows(Filter(PurchaseOrders, OrderStatus.Value = "Pending"))
```

## 6. Pending Material Requests

Control: lblPendingRequests

Property: Text

```powerfx
CountRows(Filter(MaterialRequests, RequestStatus.Value = "Pending"))
```

## 7. Total Purchase Orders

Control: lblTotalOrders

Property: Text

```powerfx
CountRows(PurchaseOrders)
```

## 8. Total Material Requests

Control: lblTotalRequests

Property: Text

```powerfx
CountRows(MaterialRequests)
```

## 9. Recent Purchase Orders

Control: galRecentOrders

Property: Items

```powerfx
SortByColumns(
    PurchaseOrders,
    "OrderDate",
    SortOrder.Descending
)
```

Display fields:
- PurchaseOrderID
- SupplierID
- MaterialID
- SiteID
- OrderedQuantity
- OrderStatus.Value
- OrderDate

## 10. Recent Material Requests

Control: galRecentRequests

Property: Items

```powerfx
SortByColumns(
    MaterialRequests,
    "RequestDate",
    SortOrder.Descending
)
```

Display fields:
- RequestID
- MaterialID
- SiteID
- RequestedQuantity
- RequestStatus.Value
- RequiredDate

## 11. Low Stock Materials

Control: galLowStock

Property: Items

```powerfx
Filter(
    AddColumns(
        Filter(Materials, IsActive = true) As material,
        AvailableStock,
        material.OpeningStock +
        Sum(
            Filter(
                StockTransactions,
                MaterialID = material.MaterialID &&
                TransactionType.Value = "Stock In"
            ),
            Quantity
        ) +
        Sum(
            Filter(
                StockTransactions,
                MaterialID = material.MaterialID &&
                TransactionType.Value = "Stock Return"
            ),
            Quantity
        ) -
        Sum(
            Filter(
                StockTransactions,
                MaterialID = material.MaterialID &&
                TransactionType.Value = "Stock Out"
            ),
            Quantity
        )
    ),
    AvailableStock > 0 &&
    AvailableStock <= ReorderLevel
)
```

## 12. Out of Stock Materials

Control: galOutOfStock

Property: Items

```powerfx
Filter(
    AddColumns(
        Filter(Materials, IsActive = true) As material,
        AvailableStock,
        material.OpeningStock +
        Sum(
            Filter(
                StockTransactions,
                MaterialID = material.MaterialID &&
                TransactionType.Value = "Stock In"
            ),
            Quantity
        ) +
        Sum(
            Filter(
                StockTransactions,
                MaterialID = material.MaterialID &&
                TransactionType.Value = "Stock Return"
            ),
            Quantity
        ) -
        Sum(
            Filter(
                StockTransactions,
                MaterialID = material.MaterialID &&
                TransactionType.Value = "Stock Out"
            ),
            Quantity
        )
    ),
    AvailableStock <= 0
)
```

## 13. Navigation Formulas

Materials:

```powerfx
Navigate(scrMaterialInventory, ScreenTransition.Fade)
```

Suppliers:

```powerfx
Navigate(scrSupplierManagement, ScreenTransition.Fade)
```

Purchase Orders:

```powerfx
Navigate(scrPurchaseManagement, ScreenTransition.Fade)
```

Material Requests:

```powerfx
Navigate(scrMaterialRequests, ScreenTransition.Fade)
```

Stock Transactions:

```powerfx
Navigate(scrStockTransactions, ScreenTransition.Fade)
```

Construction Sites:

```powerfx
Navigate(scrSiteManagement, ScreenTransition.Fade)
```

Reports:

```powerfx
Navigate(scrReports, ScreenTransition.Fade)
```

## Important Notes

- IsActive is a Yes/No column. Do not use .Value.
- SharePoint Choice columns must be read using .Value.
- Available stock is calculated using OpeningStock and StockTransactions.
- Do not create a CurrentStock column.
- Nested calculations and CountRows may be subject to SharePoint delegation limits. Test with the actual dataset.
