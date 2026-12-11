
# MaterialRequests — SharePoint List Schema

## Purpose
Stores material requests raised for construction sites and tracks their approval and fulfilment status.

## SharePoint List Name
MaterialRequests

## Columns

| Column Name | SharePoint Type | Required | Description |
|---|---|---|---|
| Title | Single line of text | Yes | Material request title |
| RequestID | Single line of text | Yes | Unique request identifier |
| MaterialID | Single line of text | Yes | Related material identifier |
| SiteID | Single line of text | Yes | Related construction site identifier |
| RequestedQuantity | Number | Yes | Quantity requested |
| RequestDate | Date only | Yes | Date request was created |
| RequiredDate | Date only | Yes | Date material is required |
| RequestedBy | Single line of text | Yes | Name of requesting person |
| RequestStatus | Choice | Yes | Current request status |

## RequestStatus Choices

- Pending
- Approved
- Rejected
- Fulfilled
- Cancelled

## Sample Data Information

The SharePoint list contains 8 material request records.

RequestID range:

- REQ001
- REQ002
- REQ003
- REQ004
- REQ005
- REQ006
- REQ007
- REQ008

The original material request sample-data sheet is the source of truth for material IDs, site IDs, quantities, dates, requester names, and statuses.

## Business Rules

1. RequestID must be unique.
2. MaterialID must refer to an existing material.
3. SiteID must refer to an existing construction site.
4. RequestedQuantity must be greater than zero.
5. RequiredDate should not be earlier than RequestDate.
6. Only active materials and active sites should be selectable for new requests.
7. New requests should normally start with Pending status.
8. Only Pending requests can be approved or rejected.
9. Rejected and Cancelled requests must not be fulfilled.
10. Only Approved requests can be fulfilled.
11. Fulfilment must create a corresponding Stock Out transaction.
12. A request must not be marked Fulfilled before its stock issue is successfully recorded.
13. Duplicate fulfilment must be prevented.

## Stock Rules

Approving a request does not reduce stock.

Rejecting a request does not change stock.

When a request is fulfilled:

- Create a Stock Out transaction.
- Use the request's MaterialID.
- Use the request's SiteID.
- Use the fulfilled quantity.
- Update RequestStatus to Fulfilled only after the stock issue succeeds.

## Relationships

- MaterialID relates to Materials.MaterialID.
- SiteID relates to ConstructionSites.SiteID.

These are text-based relationships. No SharePoint Lookup columns are used.

## Power Apps Notes

Read request status using:

```powerfx
RequestStatus.Value
```

Update request status using:

```powerfx
Patch(
    MaterialRequests,
    galMaterialRequests.Selected,
    {
        RequestStatus: {Value: "Approved"}
    }
)
```

## Excluded Columns

The finalized list does not contain:

- ApprovedBy
- ApprovalDate
- ManagerComments
