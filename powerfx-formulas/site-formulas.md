
# Construction Site Power Fx Formulas

## Purpose
Manage construction site information, monitor project status, and view material requests, purchase orders, and stock transactions related to each site.

## Data Sources
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

## 1. Screen OnVisible

Property: scrSiteManagement.OnVisible

```powerfx
Refresh(ConstructionSites);
Refresh(PurchaseOrders);
Refresh(MaterialRequests);
Refresh(StockTransactions)
```

## 2. Construction Sites Gallery

Control: galSites

Property: Items

```powerfx
SortByColumns(
    ConstructionSites,
    "Title",
    SortOrder.Ascending
)
```

## 3. Search Construction Sites

Control: txtSearchSite

Property: Items

```powerfx
Filter(
    ConstructionSites,
    IsBlank(txtSearchSite.Text) ||
    StartsWith(Title, txtSearchSite.Text) ||
    StartsWith(SiteID, txtSearchSite.Text) ||
    StartsWith(SiteEngineer, txtSearchSite.Text)
)
```

## 4. Project Status Filter

Control: cmbSiteStatus

Property: Items

```powerfx
Choices(ConstructionSites.ProjectStatus)
```

Gallery Items:

```powerfx
Filter(
    ConstructionSites,
    IsBlank(cmbSiteStatus.Selected.Value) ||
    ProjectStatus.Value = cmbSiteStatus.Selected.Value
)
```

## 5. Add New Site

Button: btnAddSite

Property: OnSelect

```powerfx
Set(varSelectedSite, Blank());
NewForm(frmSite);
Set(varShowSiteForm, true)
```

## 6. Edit Site

Button: btnEditSite

Property: OnSelect

```powerfx
Set(varSelectedSite, galSites.Selected);
EditForm(frmSite);
Set(varShowSiteForm, true)
```

## 7. Site Form Properties

Control: frmSite

DataSource:

```powerfx
ConstructionSites
```

Item:

```powerfx
varSelectedSite
```

## 8. Save Site

Button: btnSaveSite

Property: OnSelect

```powerfx
If(
    IsBlank(txtSiteName.Text) ||
    IsBlank(txtSiteID.Text) ||
    IsBlank(txtSiteEngineer.Text) ||
    dpSiteStartDate.SelectedDate >
    dpSiteCompletionDate.SelectedDate,
    Notify(
        "Please enter valid site information and dates.",
        NotificationType.Error
    ),
    SubmitForm(frmSite)
)
```

## 9. Site Form OnSuccess

```powerfx
Refresh(ConstructionSites);
Set(varShowSiteForm, false);
Set(varSelectedSite, Blank());
Notify(
    "Construction site saved successfully.",
    NotificationType.Success
)
```

## 10. Site Form OnFailure

```powerfx
Notify(
    "Unable to save construction site.",
    NotificationType.Error
)
```

## 11. Cancel Site Form

Button: btnCancelSite

Property: OnSelect

```powerfx
ResetForm(frmSite);
Set(varShowSiteForm, false);
Set(varSelectedSite, Blank())
```

## 12. Active Site Count

Control: lblActiveSiteCount

Property: Text

```powerfx
CountRows(
    Filter(
        ConstructionSites,
        ProjectStatus.Value = "Active"
    )
)
```

## 13. Site Purchase Orders

Control: galSitePurchaseOrders

Property: Items

```powerfx
Filter(
    PurchaseOrders,
    SiteID = galSites.Selected.SiteID
)
```

## 14. Site Material Requests

Control: galSiteRequests

Property: Items

```powerfx
Filter(
    MaterialRequests,
    SiteID = galSites.Selected.SiteID
)
```

## 15. Site Stock Transactions

Control: galSiteTransactions

Property: Items

```powerfx
Filter(
    StockTransactions,
    SiteID = galSites.Selected.SiteID
)
```

## 16. Site Status Update

Button: btnPutSiteOnHold

Property: OnSelect

```powerfx
If(
    galSites.Selected.ProjectStatus.Value = "Active",
    Patch(
        ConstructionSites,
        galSites.Selected,
        {
            ProjectStatus: {Value: "On Hold"}
        }
    );
    Refresh(ConstructionSites);
    Notify(
        "Site status updated to On Hold.",
        NotificationType.Success
    )
)
```

## Important Notes

- SiteID must be unique.
- PurchaseOrders, MaterialRequests, and StockTransactions store SiteID as text.
- No SharePoint Lookup columns are used.
- Site-specific stock transaction views do not include opening stock as a site-level balance.
- ProjectStatus is a Choice column.
