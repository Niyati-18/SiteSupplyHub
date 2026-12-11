
# MaterialRequests — SharePoint List Schema

## 1. Purpose
Stores material requests raised for construction sites and tracks their approval, rejection, cancellation, and fulfilment.

## 2. SharePoint List
List Name: MaterialRequests

## 3. Columns

| Column Name | SharePoint Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| RequestID | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| SiteID | Single line of text | Yes |
| RequestedQuantity | Number | Yes |
| RequestDate | Date only | Yes |
| RequiredDate | Date only | Yes |
| RequestedBy | Single line of text | Yes |
| RequestStatus | Choice | Yes |

## 4. RequestStatus Choices
- Pending
- Approved
- Rejected
- Fulfilled
- Cancelled

## 5. Actual Sample Records

| Title | RequestID | MaterialID | SiteID | RequestedQuantity | RequestDate | RequiredDate | RequestedBy | RequestStatus |
|---|---|---|---|---:|---|---|---|---|
| Cement Request - Riverside Heights | REQ001 | MAT001 | SITE001 | 50 | 2026-12-02 | 2026-12-12 | Kunal Desai | Fulfilled |
| Steel Request - Greenfield Residency | REQ002 | MAT002 | SITE002 | 2 | 2026-12-04 | 2026-12-18 | Priya Shah | Approved |
| Bricks Request - Metro Commercial Complex | REQ003 | MAT003 | SITE003 | 1500 | 2026-12-05 | 2026-12-15 | Rahul Patel | Pending |
| River Sand Request - Riverside Heights | REQ004 | MAT004 | SITE001 | 100 | 2026-12-06 | 2026-12-16 | Kunal Desai | Approved |
| Concrete Request - Greenfield Residency | REQ005 | MAT006 | SITE002 | 10 | 2026-12-07 | 2026-12-20 | Priya Shah | Fulfilled |
| Floor Tiles Request - Lakeview Villa Project | REQ006 | MAT007 | SITE005 | 30 | 2026-12-08 | 2026-12-22 | Anjali Rao | Pending |
| Wall Paint Request - Metro Commercial Complex | REQ007 | MAT008 | SITE003 | 15 | 2026-12-09 | 2026-12-19 | Rahul Patel | Rejected |
| PVC Pipes Request - Sunrise Industrial Park | REQ008 | MAT010 | SITE004 | 40 | 2026-12-10 | 2026-12-28 | Mehul Joshi | Cancelled |

## 6. Business Rules

1. RequestID must be unique.
2. MaterialID must match an existing material.
3. SiteID must match an existing construction site.
4. RequestedQuantity must be greater than zero.
5. RequiredDate should not be earlier than RequestDate.
6. Only active materials and active sites should be selectable for new requests.
7. New requests should normally start with Pending status.
8. Only Pending requests can be approved or rejected.
9. Rejected and Cancelled requests must not be fulfilled.
10. Only Approved requests can be fulfilled.
11. Fulfilment must create a corresponding Stock Out transaction.
12. A request must not be marked Fulfilled before its stock issue succeeds.
13. Duplicate fulfilment must be prevented.

## 7. Stock Rules

- Approval does not reduce available stock.
- Rejection does not change available stock.
- Cancellation does not change available stock.
- Fulfilment records the actual issued quantity as Stock Out.
- The corresponding transaction must use the request's MaterialID and SiteID.
- Check available stock before recording Stock Out.
- Do not assume that a request's full RequestedQuantity was issued unless the actual issue matches it.

## 8. Relationships

- MaterialID → Materials.MaterialID
- SiteID → ConstructionSites.SiteID

These are text-based relationships. No SharePoint Lookup columns are used.

## 9. Power Apps Notes

Read request status:

```powerfx
RequestStatus.Value
```

Patch request status:

```powerfx
Patch(
    MaterialRequests,
    galMaterialRequests.Selected,
    {
        RequestStatus: {Value: "Approved"}
    }
)
```

## 10. Excluded Columns

The finalized SharePoint list does not contain:

- ApprovedBy
- ApprovalDate
- ManagerComments

Do not add these fields to the application data model unless the SharePoint schema is deliberately changed.
