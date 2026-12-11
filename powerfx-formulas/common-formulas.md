
# Common Power Fx Formulas

## Purpose
This file contains shared formulas for application initialization, navigation, validation, notifications, and reusable UI behavior.

## 1. App OnStart

Property: App.OnStart

```powerfx
Set(varAppName, "SiteSupplyHub");
Set(varShowMaterialForm, false);
Set(varShowPOForm, false);
Set(varShowRequestForm, false);
Set(varShowTransactionForm, false);
Set(varShowSiteForm, false);
Set(varSelectedMaterial, Blank());
Set(varSelectedPO, Blank());
Set(varSelectedRequest, Blank());
Set(varSelectedTransaction, Blank());
Set(varSelectedSite, Blank());
Set(varCurrentUser, User().FullName)
```

## 2. Load SharePoint Data

Use this formula when the application needs to load collections.

```powerfx
Concurrent(
    ClearCollect(colMaterials, Materials),
    ClearCollect(colSuppliers, Suppliers),
    ClearCollect(colSites, ConstructionSites),
    ClearCollect(colPurchaseOrders, PurchaseOrders),
    ClearCollect(colMaterialRequests, MaterialRequests),
    ClearCollect(colStockTransactions, StockTransactions)
)
```

Note:
Refresh the SharePoint data sources before reloading collections when fresh data is required.

## 3. Refresh All Data Sources

```powerfx
Concurrent(
    Refresh(Materials),
    Refresh(Suppliers),
    Refresh(ConstructionSites),
    Refresh(PurchaseOrders),
    Refresh(MaterialRequests),
    Refresh(StockTransactions)
)
```

## 4. Navigation Formulas

Dashboard:

```powerfx
Navigate(scrDashboard, ScreenTransition.Fade)
```

Material Inventory:

```powerfx
Navigate(scrMaterialInventory, ScreenTransition.Fade)
```

Supplier Management:

```powerfx
Navigate(scrSupplierManagement, ScreenTransition.Fade)
```

Purchase Management:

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

Site Management:

```powerfx
Navigate(scrSiteManagement, ScreenTransition.Fade)
```

Reports:

```powerfx
Navigate(scrReports, ScreenTransition.Fade)
```

## 5. Back Button

```powerfx
Back()
```

## 6. Confirmation Message

```powerfx
Notify(
    "Operation completed successfully.",
    NotificationType.Success
)
```

## 7. Error Message

```powerfx
Notify(
    "Something went wrong. Please try again.",
    NotificationType.Error
)
```

## 8. Warning Message

```powerfx
Notify(
    "Please review the entered information.",
    NotificationType.Warning
)
```

## 9. Current User

```powerfx
User().FullName
```

## 10. Current User Email

```powerfx
User().Email
```

## 11. Current Date

```powerfx
Today()
```

## 12. Current Date and Time

```powerfx
Now()
```

## 13. Reset All Forms

```powerfx
ResetForm(frmMaterial);
ResetForm(frmPurchaseOrder);
ResetForm(frmMaterialRequest);
ResetForm(frmStockTransaction);
ResetForm(frmSite)
```

Only use this formula if all five forms exist in the application.

## 14. Empty Gallery Message

Control: lblEmptyState

Property: Visible

```powerfx
IsEmpty(galMaterials.AllItems)
```

For other galleries, replace galMaterials with the corresponding gallery name.

## 15. Status Color Logic

### Active / Approved / Received / Completed

```powerfx
ColorValue("#16A34A")
```

### Pending / Partially Received / On Hold

```powerfx
ColorValue("#F59E0B")
```

### Rejected / Cancelled / Inactive

```powerfx
ColorValue("#DC2626")
```

### Default / Information

```powerfx
ColorValue("#2563EB")
```

## 16. Standard Screen Background

```powerfx
ColorValue("#F4F6FA")
```

## 17. Standard Card Background

```powerfx
ColorValue("#FFFFFF")
```

## 18. Standard Text Colors

Primary text:

```powerfx
ColorValue("#1F2937")
```

Secondary text:

```powerfx
ColorValue("#64748B")
```

## 19. Standard Border Color

```powerfx
ColorValue("#E2E8F0")
```

## 20. Important Power Fx and SharePoint Rules

- Use .Value when reading SharePoint Choice columns.
- Use {Value: "Choice"} when patching SharePoint Choice columns.
- Do not use .Value for Yes/No columns.
- Materials.IsActive is a Boolean column.
- IDs are Single line of text columns.
- Cross-list relationships use text IDs, not Lookup columns.
- Do not create columns that are not included in the finalized SharePoint schema.
- Do not calculate available stock using PurchaseOrders.ReceivedQuantity.
- Available stock is calculated using OpeningStock and StockTransactions.
- Stock Out must never cause negative inventory.
- Do not delete materials or sites that have historical records.
- Use Refresh() after successful SharePoint updates.
- Validate all formulas in Power Apps Studio before deployment.
- Be aware of SharePoint delegation limits when using CountRows, Sum, AddColumns, and nested Filter operations.
