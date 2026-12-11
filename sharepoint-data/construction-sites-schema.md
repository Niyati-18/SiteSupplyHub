
# ConstructionSites — SharePoint List Schema

## Purpose
Stores construction project and site information used throughout SiteSupplyHub.

## SharePoint List Name
ConstructionSites

## Columns

| Column Name | SharePoint Type | Required | Description |
|---|---|---|---|
| Title | Single line of text | Yes | Construction site name |
| SiteID | Single line of text | Yes | Unique site identifier |
| Location | Multiple lines of text | Yes | Site location or address |
| SiteEngineer | Single line of text | Yes | Assigned site engineer |
| SiteEngineerEmail | Single line of text | No | Site engineer email |
| StartDate | Date only | Yes | Project start date |
| ExpectedCompletionDate | Date only | Yes | Expected project completion date |
| ProjectStatus | Choice | Yes | Current project status |

## ProjectStatus Choices

- Active
- Completed
- On Hold
- Cancelled

## Sample Data Information

The SharePoint list contains 5 construction site records.

SiteID range:

- SITE001
- SITE002
- SITE003
- SITE004
- SITE005

The original site sample-data sheet is the source of truth for site names, locations, engineers, email addresses, and project dates.

## Business Rules

1. SiteID must be unique.
2. Only Active sites should be available for new purchase orders and material requests.
3. Completed, On Hold, and Cancelled sites should not be selectable for new operational records.
4. Existing purchase orders, requests, and transactions must retain their SiteID.
5. Site records with historical activity should not be deleted.
6. ExpectedCompletionDate should not be earlier than StartDate.

## Relationships

ConstructionSites is related to other lists through SiteID:

- PurchaseOrders.SiteID
- MaterialRequests.SiteID
- StockTransactions.SiteID

These relationships use Single line of text fields, not SharePoint Lookup columns.

## Power Apps Notes

Read the Choice value using:

```powerfx
ProjectStatus.Value
```

Get active sites:

```powerfx
Filter(
    ConstructionSites,
    ProjectStatus.Value = "Active"
)
```

Update project status:

```powerfx
Patch(
    ConstructionSites,
    galSites.Selected,
    {
        ProjectStatus: {Value: "On Hold"}
    }
)
```
