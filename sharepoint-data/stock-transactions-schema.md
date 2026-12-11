
# StockTransactions — SharePoint List Schema

## Purpose
Stores every stock movement in SiteSupplyHub, including received materials, issued materials, and returned materials.

## SharePoint List Name
StockTransactions

## Columns

| Column Name | SharePoint Type | Required | Description |
|---|---|---|---|
| Title | Single line of text | Yes | Transaction title |
| TransactionID | Single line of text | Yes | Unique transaction identifier |
| MaterialID | Single line of text | Yes | Related material identifier |
| SiteID | Single line of text | No | Related construction site identifier |
| TransactionType | Choice | Yes | Type of stock movement |
| Quantity | Number | Yes | Quantity involved in transaction |
| TransactionDate | Date only | Yes | Date of transaction |

## TransactionType Choices

- Stock In
- Stock Out
- Stock Return

## Sample Data Information

The SharePoint list contains 6 stock transaction records.

TransactionID range:

- TRX001
- TRX002
- TRX003
- TRX004
- TRX005
- TRX006

The original stock transaction sample-data sheet is the source of truth for material IDs, site IDs, transaction types, quantities, and dates.

## Business Rules

1. TransactionID must be unique.
2. MaterialID must refer to an existing material.
3. SiteID is optional.
4. Quantity must always be greater than zero.
5. TransactionDate must contain the transaction date.
6. Stock In increases available stock.
7. Stock Out decreases available stock.
8. Stock Return increases available stock.
9. Stock Out must never cause available stock to become negative.
10. Transactions should be recorded rather than editing historical stock balances.
11. Historical transactions must not be deleted during normal operations.

## Available Stock Calculation

AvailableStock = OpeningStock + Stock In + Stock Return - Stock Out

The OpeningStock value comes from the Materials list.

All matching transactions must be included in the global material stock calculation, including transactions where SiteID is blank.

## Site-Specific Reporting

Transactions can be filtered by MaterialID and SiteID for site-specific reporting.

However, OpeningStock is stored at the material level, not the site level.

Therefore, do not treat OpeningStock as an individual site's opening balance.

## Relationships

- MaterialID relates to Materials.MaterialID.
- SiteID relates to ConstructionSites.SiteID when provided.

These are text-based relationships. No SharePoint Lookup columns are used.

## Power Apps Notes

Read transaction type using:

```powerfx
TransactionType.Value
```

Patch a transaction type using:

```powerfx
{
    TransactionType: {Value: "Stock In"}
}
```

## Excluded Columns

The finalized list does not contain:

- ReferenceID
- Remarks
- RecordedBy
