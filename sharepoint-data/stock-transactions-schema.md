
# StockTransactions — SharePoint List Schema

## 1. Purpose
Stores all stock movements in SiteSupplyHub, including received materials, issued materials, and returned materials.

## 2. SharePoint List
List Name: StockTransactions

## 3. Columns

| Column Name | SharePoint Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| TransactionID | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| SiteID | Single line of text | No |
| TransactionType | Choice | Yes |
| Quantity | Number | Yes |
| TransactionDate | Date only | Yes |

## 4. TransactionType Choices
- Stock In
- Stock Out
- Stock Return

## 5. Actual Sample Records

| Title | TransactionID | MaterialID | SiteID | TransactionType | Quantity | TransactionDate |
|---|---|---|---|---|---:|---|
| Cement received - Riverside Heights | TRX001 | MAT001 | SITE001 | Stock In | 300 | 2026-12-02 |
| Steel received - Greenfield Residency | TRX002 | MAT002 | SITE002 | Stock In | 4 | 2026-12-05 |
| Concrete received - Greenfield Residency | TRX003 | MAT006 | SITE002 | Stock In | 20 | 2026-12-08 |
| Cement issued - Riverside Heights | TRX004 | MAT001 | SITE001 | Stock Out | 50 | 2026-12-10 |
| Concrete issued - Greenfield Residency | TRX005 | MAT006 | SITE002 | Stock Out | 10 | 2026-12-10 |
| Unused cement returned - Riverside Heights | TRX006 | MAT001 | SITE001 | Stock Return | 5 | 2026-12-11 |

## 6. Business Rules

1. TransactionID must be unique.
2. MaterialID must match an existing material.
3. SiteID is optional.
4. Quantity must always be greater than zero.
5. Stock In increases available stock.
6. Stock Out decreases available stock.
7. Stock Return increases available stock.
8. Stock Out must never cause available stock to become negative.
9. Record stock movements as transactions instead of manually changing stock balances.
10. Historical transactions should not be deleted during normal operations.

## 7. Available Stock Calculation

AvailableStock = OpeningStock + Stock In + Stock Return - Stock Out

OpeningStock is taken from the Materials list.

All matching transactions must be included in the global material stock calculation, including transactions where SiteID is blank.

## 8. Site-Specific Reporting

Transactions can be filtered by MaterialID and SiteID for site-specific reporting.

OpeningStock is stored at the material level, not the site level.

Do not treat the material's OpeningStock as an individual construction site's opening balance.

## 9. Relationships

- MaterialID → Materials.MaterialID
- SiteID → ConstructionSites.SiteID (when provided)

These are text-based relationships. No SharePoint Lookup columns are used.

## 10. Cross-List Sample Data Consistency

The sample transactions correspond to these records:

| TransactionID | Related Record | Purpose |
|---|---|---|
| TRX001 | PO001 | Records 300 units of cement received |
| TRX002 | PO002 | Records 4 metric tons of steel received |
| TRX003 | PO005 | Records 20 cubic meters of concrete received |
| TRX004 | REQ001 | Records 50 bags of cement issued |
| TRX005 | REQ005 | Records 10 cubic meters of concrete issued |
| TRX006 | MAT001 | Records 5 bags of cement returned |

## 11. Power Apps Notes

Read transaction type:

```powerfx
TransactionType.Value
```

Patch transaction type:

```powerfx
{
    TransactionType: {Value: "Stock In"}
}
```

## 12. Excluded Columns

The finalized SharePoint list does not contain:

- ReferenceID
- Remarks
- RecordedBy
