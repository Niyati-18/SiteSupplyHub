
# ConstructionSites — SharePoint List Schema

## 1. Purpose
Stores construction project information, site locations, assigned engineers, project dates, and project status.

## 2. SharePoint List
List Name: ConstructionSites

## 3. Columns

| Column Name | SharePoint Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| SiteID | Single line of text | Yes |
| Location | Multiple lines of text | Yes |
| SiteEngineer | Single line of text | Yes |
| SiteEngineerEmail | Single line of text | No |
| StartDate | Date only | Yes |
| ExpectedCompletionDate | Date only | Yes |
| ProjectStatus | Choice | Yes |

## 4. ProjectStatus Choices
- Active
- Completed
- On Hold
- Cancelled

## 5. Actual Sample Records

| Title | SiteID | Location | SiteEngineer | SiteEngineerEmail | StartDate | ExpectedCompletionDate | ProjectStatus |
|---|---|---|---|---|---|---|---|
| Riverside Heights | SITE001 | Near Sama-Savli Road, Vadodara, Gujarat | Kunal Desai | kunal.desai@example.com | 2026-01-05 | 2027-06-30 | Active |
| Greenfield Residency | SITE002 | Waghodia Road, Vadodara, Gujarat | Priya Shah | priya.shah@example.com | 2026-02-01 | 2027-09-30 | Active |
| Metro Commercial Complex | SITE003 | Atladara, Vadodara, Gujarat | Rahul Patel | rahul.patel@example.com | 2025-08-15 | 2026-12-20 | Active |
| Sunrise Industrial Park | SITE004 | Savli GIDC, Vadodara, Gujarat | Mehul Joshi | mehul.joshi@example.com | 2025-04-10 | 2026-10-31 | On Hold |
| Lakeview Villa Project | SITE005 | Bhaily, Vadodara, Gujarat | Anjali Rao | anjali.rao@example.com | 2024-11-01 | 2026-03-31 | Completed |

## 6. Business Rules

1. SiteID must be unique.
2. Only Active sites should be available for new purchase orders and material requests.
3. Completed, On Hold, and Cancelled sites should not be available for new operational records.
4. Existing purchase orders, requests, and transactions must retain their original SiteID.
5. Sites with historical activity should not be deleted.
6. ExpectedCompletionDate should not be earlier than StartDate.
7. ProjectStatus must use one of the configured Choice values.

## 7. Relationships

ConstructionSites.SiteID is referenced by:

- PurchaseOrders.SiteID
- MaterialRequests.SiteID
- StockTransactions.SiteID

These are text-based relationships. No SharePoint Lookup columns are used.

## 8. Power Apps Notes

Read status:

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

Update site status:

```powerfx
Patch(
    ConstructionSites,
    galSites.Selected,
    {
        ProjectStatus: {Value: "On Hold"}
    }
)
```

## 9. Sample Data Note

The five construction site records are fictional sample project records.

The dates and project statuses are retained exactly as provided in the original sample-data sheet. Some sample completion dates are in the past; they have not been changed.
