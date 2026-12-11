
# Material Request Power Fx Formulas

## Purpose
Manage construction material requests submitted by site personnel, review requests, and track approval and fulfilment.

## Data Sources
- MaterialRequests
- Materials
- ConstructionSites
- StockTransactions

## 1. Screen OnVisible

Property: scrMaterialRequests.OnVisible

```powerfx
Refresh(MaterialRequests);
Refresh(Materials);
Refresh(ConstructionSites);
Refresh(StockTransactions)
```

## 2. Requests Gallery

Control: galMaterialRequests

Property: Items

```powerfx
SortByColumns(
    MaterialRequests,
    "RequestDate",
    SortOrder.Descending
)
```

## 3. Search Requests

Control: txtSearchRequest

Property: Items

```powerfx
Filter(
    MaterialRequests,
    IsBlank(txtSearchRequest.Text) ||
    StartsWith(RequestID, txtSearchRequest.Text) ||
    StartsWith(MaterialID, txtSearchRequest.Text) ||
    StartsWith(SiteID, txtSearchRequest.Text)
)
```

## 4. Request Status Filter

Control: cmbRequestStatus

Property: Items

```powerfx
Choices(MaterialRequests.RequestStatus)
```

Gallery Items:

```powerfx
Filter(
    MaterialRequests,
    IsBlank(cmbRequestStatus.Selected.Value) ||
    RequestStatus.Value = cmbRequestStatus.Selected.Value
)
```

## 5. Material Dropdown

Control: cmbRequestMaterial

Property: Items

```powerfx
Filter(
    Materials,
    IsActive = true
)
```

## 6. Site Dropdown

Control: cmbRequestSite

Property: Items

```powerfx
Filter(
    ConstructionSites,
    ProjectStatus.Value = "Active"
)
```

## 7. Add New Request

Button: btnAddRequest

Property: OnSelect

```powerfx
Set(varSelectedRequest, Blank());
NewForm(frmMaterialRequest);
Set(varShowRequestForm, true)
```

## 8. Save Request

Button: btnSaveRequest

Property: OnSelect

```powerfx
If(
    IsBlank(cmbRequestMaterial.Selected.MaterialID) ||
    IsBlank(cmbRequestSite.Selected.SiteID) ||
    Value(txtRequestedQuantity.Text) <= 0 ||
    IsBlank(txtRequestedBy.Text) ||
    dpRequestDate.SelectedDate > dpRequiredDate.SelectedDate,
    Notify(
        "Please enter valid request details and dates.",
        NotificationType.Error
    ),
    SubmitForm(frmMaterialRequest)
)
```

## 9. Request Form Properties

Control: frmMaterialRequest

DataSource:

```powerfx
MaterialRequests
```

Item:

```powerfx
varSelectedRequest
```

## 10. Form OnSuccess

```powerfx
Refresh(MaterialRequests);
Set(varShowRequestForm, false);
Set(varSelectedRequest, Blank());
Notify(
    "Material request submitted successfully.",
    NotificationType.Success
)
```

## 11. Approve Request

Button: btnApproveRequest

Property: OnSelect

```powerfx
If(
    galMaterialRequests.Selected.RequestStatus.Value = "Pending",
    Patch(
        MaterialRequests,
        galMaterialRequests.Selected,
        {
            RequestStatus: {Value: "Approved"}
        }
    );
    Refresh(MaterialRequests);
    Notify(
        "Material request approved.",
        NotificationType.Success
    ),
    Notify(
        "Only Pending requests can be approved.",
        NotificationType.Warning
    )
)
```

## 12. Reject Request

Button: btnRejectRequest

Property: OnSelect

```powerfx
If(
    galMaterialRequests.Selected.RequestStatus.Value = "Pending",
    Patch(
        MaterialRequests,
        galMaterialRequests.Selected,
        {
            RequestStatus: {Value: "Rejected"}
        }
    );
    Refresh(MaterialRequests);
    Notify(
        "Material request rejected.",
        NotificationType.Success
    ),
    Notify(
        "Only Pending requests can be rejected.",
        NotificationType.Warning
    )
)
```

## 13. Fulfil Request

Fulfilment must create a Stock Out transaction.

Button: btnFulfilRequest

Property: OnSelect

```powerfx
With(
    {
        selectedRequest: galMaterialRequests.Selected
    },
    If(
        selectedRequest.RequestStatus.Value <> "Approved",
        Notify(
            "Only approved requests can be fulfilled.",
            NotificationType.Warning
        ),
        If(
            CountRows(
                Filter(
                    StockTransactions,
                    MaterialID = selectedRequest.MaterialID &&
                    TransactionType.Value = "Stock Out"
                )
            ) > 0 &&
            false,
            Notify(
                "Unable to continue.",
                NotificationType.Error
            ),
            Notify(
                "Check available stock and record a Stock Out transaction before marking this request Fulfilled.",
                NotificationType.Information
            )
        )
    )
)
```

## Important Notes

- Approval and rejection do not change stock.
- Fulfilment must create a Stock Out transaction.
- RequestedQuantity must be greater than zero.
- RequestStatus must be updated to Fulfilled only after the corresponding stock issue is successfully recorded.
- The SharePoint list does not contain ApprovedBy, ApprovalDate, or ManagerComments.
- Implement duplicate fulfilment protection before production use.
