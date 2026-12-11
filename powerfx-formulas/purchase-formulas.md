
# Purchase Management Power Fx Formulas

## Purpose
Manage purchase orders, select active suppliers and materials, track order status, and record received quantities.

## Data Sources
- PurchaseOrders
- Suppliers
- Materials
- ConstructionSites
- StockTransactions

## 1. Screen OnVisible

Property: scrPurchaseManagement.OnVisible

```powerfx
Refresh(PurchaseOrders);
Refresh(Suppliers);
Refresh(Materials);
Refresh(ConstructionSites);
Refresh(StockTransactions)
```

## 2. Purchase Orders Gallery

Control: galPurchaseOrders

Property: Items

```powerfx
SortByColumns(
    PurchaseOrders,
    "OrderDate",
    SortOrder.Descending
)
```

## 3. Search Purchase Orders

Control: txtSearchPO

Property: Gallery Items

```powerfx
Filter(
    PurchaseOrders,
    IsBlank(txtSearchPO.Text) ||
    StartsWith(PurchaseOrderID, txtSearchPO.Text) ||
    StartsWith(SupplierID, txtSearchPO.Text) ||
    StartsWith(MaterialID, txtSearchPO.Text)
)
```

## 4. Supplier Dropdown

Control: cmbSupplier

Property: Items

```powerfx
Filter(
    Suppliers,
    SupplierStatus.Value = "Active"
)
```

Display field:

```powerfx
Title
```

Save the selected supplier ID:

```powerfx
cmbSupplier.Selected.SupplierID
```

## 5. Material Dropdown

Control: cmbPOMaterial

Property: Items

```powerfx
Filter(
    Materials,
    IsActive = true
)
```

Selected Material ID:

```powerfx
cmbPOMaterial.Selected.MaterialID
```

## 6. Construction Site Dropdown

Control: cmbPOSite

Property: Items

```powerfx
Filter(
    ConstructionSites,
    ProjectStatus.Value = "Active"
)
```

Selected Site ID:

```powerfx
cmbPOSite.Selected.SiteID
```

## 7. Add Purchase Order

Button: btnAddPO

Property: OnSelect

```powerfx
Set(varSelectedPO, Blank());
NewForm(frmPurchaseOrder);
Set(varShowPOForm, true)
```

## 8. Edit Purchase Order

Button: btnEditPO

Property: OnSelect

```powerfx
If(
    galPurchaseOrders.Selected.OrderStatus.Value = "Draft" ||
    galPurchaseOrders.Selected.OrderStatus.Value = "Pending",
    Set(varSelectedPO, galPurchaseOrders.Selected);
    EditForm(frmPurchaseOrder);
    Set(varShowPOForm, true),
    Notify(
        "Only Draft or Pending purchase orders can be edited.",
        NotificationType.Warning
    )
)
```

## 9. Purchase Order Form

Control: frmPurchaseOrder

DataSource:

```powerfx
PurchaseOrders
```

Item:

```powerfx
varSelectedPO
```

## 10. Save Purchase Order

Button: btnSavePO

Property: OnSelect

```powerfx
If(
    IsBlank(cmbSupplier.Selected.SupplierID) ||
    IsBlank(cmbPOMaterial.Selected.MaterialID) ||
    IsBlank(cmbPOSite.Selected.SiteID) ||
    Value(txtOrderedQuantity.Text) <= 0 ||
    Value(txtUnitPrice.Text) < 0,
    Notify(
        "Please enter valid purchase order details.",
        NotificationType.Error
    ),
    SubmitForm(frmPurchaseOrder)
)
```

Form OnSuccess:

```powerfx
Refresh(PurchaseOrders);
Set(varShowPOForm, false);
Set(varSelectedPO, Blank());
Notify(
    "Purchase order saved successfully.",
    NotificationType.Success
)
```

Form OnFailure:

```powerfx
Notify(
    "Unable to save purchase order.",
    NotificationType.Error
)
```

## 11. Approve Purchase Order

Button: btnApprovePO

Property: OnSelect

```powerfx
If(
    galPurchaseOrders.Selected.OrderStatus.Value = "Pending",
    Patch(
        PurchaseOrders,
        galPurchaseOrders.Selected,
        {
            OrderStatus: {Value: "Approved"}
        }
    );
    Refresh(PurchaseOrders);
    Notify(
        "Purchase order approved.",
        NotificationType.Success
    ),
    Notify(
        "Only Pending purchase orders can be approved.",
        NotificationType.Warning
    )
)
```

## 12. Cancel Purchase Order

Button: btnCancelPO

Property: OnSelect

```powerfx
If(
    galPurchaseOrders.Selected.OrderStatus.Value = "Draft" ||
    galPurchaseOrders.Selected.OrderStatus.Value = "Pending" ||
    galPurchaseOrders.Selected.OrderStatus.Value = "Approved",
    Patch(
        PurchaseOrders,
        galPurchaseOrders.Selected,
        {
            OrderStatus: {Value: "Cancelled"}
        }
    );
    Refresh(PurchaseOrders);
    Notify(
        "Purchase order cancelled.",
        NotificationType.Success
    ),
    Notify(
        "This purchase order cannot be cancelled.",
        NotificationType.Warning
    )
)
```

## 13. Record Received Quantity

The received quantity is tracking information only.
The actual stock increase must be recorded as a Stock In transaction.

Button: btnRecordReceipt

Property: OnSelect

```powerfx
With(
    {
        selectedPO: galPurchaseOrders.Selected,
        newReceivedQty: Value(txtReceivedQuantity.Text)
    },
    If(
        newReceivedQty <= 0,
        Notify(
            "Enter a quantity greater than zero.",
            NotificationType.Error
        ),
        If(
            selectedPO.OrderStatus.Value <> "Approved" &&
            selectedPO.OrderStatus.Value <> "Partially Received",
            Notify(
                "Only approved purchase orders can receive materials.",
                NotificationType.Warning
            ),
            If(
                selectedPO.ReceivedQuantity + newReceivedQty >
                selectedPO.OrderedQuantity,
                Notify(
                    "Received quantity cannot exceed ordered quantity.",
                    NotificationType.Error
                ),
                Patch(
                    PurchaseOrders,
                    selectedPO,
                    {
                        ReceivedQuantity:
                            selectedPO.ReceivedQuantity + newReceivedQty,
                        OrderStatus:
                            If(
                                selectedPO.ReceivedQuantity + newReceivedQty =
                                selectedPO.OrderedQuantity,
                                {Value: "Received"},
                                {Value: "Partially Received"}
                            )
                    }
                );
                Refresh(PurchaseOrders);
                Notify(
                    "Received quantity updated. Record the corresponding Stock In transaction.",
                    NotificationType.Success
                )
            )
        )
    )
)
```

## Important Notes

- One purchase order represents one material for one construction site.
- PurchaseOrderID must be unique.
- ReceivedQuantity cannot exceed OrderedQuantity.
- A receipt must also create a Stock In transaction.
- Do not calculate stock by adding PurchaseOrders.ReceivedQuantity.
- Avoid recording the same physical receipt twice.
- For production use, receipt recording and Stock In creation should be implemented as one controlled workflow, preferably with duplicate protection and error handling.
