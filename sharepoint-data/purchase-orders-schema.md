
# PurchaseOrders — SharePoint List Schema

## Purpose
Stores purchase orders raised for construction materials and their delivery progress.

## SharePoint List Name
PurchaseOrders

## Columns

| Column Name | SharePoint Type | Required | Description |
|---|---|---|---|
| Title | Single line of text | Yes | Purchase order title |
| PurchaseOrderID | Single line of text | Yes | Unique purchase order identifier |
| SupplierID | Single line of text | Yes | Related supplier identifier |
| MaterialID | Single line of text | Yes | Related material identifier |
| SiteID | Single line of text | Yes | Related construction site identifier |
| OrderedQuantity | Number | Yes | Total quantity ordered |
| UnitPrice | Currency | Yes | Purchase price per unit |
| OrderDate | Date only | Yes | Purchase order date |
| ExpectedDeliveryDate | Date only | Yes | Expected delivery date |
| ReceivedQuantity | Number | Yes | Quantity received so far |
| OrderStatus | Choice | Yes | Current purchase order status |
| Notes | Multiple lines of text | No | Additional purchase order notes |

## OrderStatus Choices

- Draft
- Pending
- Approved
- Partially Received
- Received
- Cancelled

## Sample Data Information

The SharePoint list contains 8 purchase order records.

PurchaseOrderID range:

- PO001
- PO002
- PO003
- PO004
- PO005
- PO006
- PO007
- PO008

The original purchase order sample-data sheet is the source of truth for supplier IDs, material IDs, site IDs, quantities, prices, dates, statuses, and notes.

## Business Rules

1. PurchaseOrderID must be unique.
2. Each purchase order represents one material for one construction site.
3. SupplierID must refer to an existing supplier.
4. MaterialID must refer to an existing material.
5. SiteID must refer to an existing construction site.
6. New purchase orders should use active suppliers, active materials, and active construction sites.
7. OrderedQuantity must be greater than zero.
8. ReceivedQuantity must be greater than or equal to zero.
9. ReceivedQuantity must never exceed OrderedQuantity.
10. ReceivedQuantity should start at zero for a new purchase order.
11. A partially received order uses Partially Received status.
12. A fully received order uses Received status.
13. Cancelled purchase orders must not accept new receipts.

## Stock Receipt Rules

Receiving a purchase order must create a corresponding Stock In transaction.

PurchaseOrders.ReceivedQuantity is a tracking field only.

Do not add ReceivedQuantity directly to available stock because the actual stock increase is already represented by StockTransactions.

A receipt workflow must prevent the same physical receipt from being recorded twice.

## Relationships

- SupplierID relates to Suppliers.SupplierID.
- MaterialID relates to Materials.MaterialID.
- SiteID relates to ConstructionSites.SiteID.

All relationships use text IDs. No SharePoint Lookup columns are used.

## Power Apps Notes

Read order status using:

```powerfx
OrderStatus.Value
```

Patch a status using:

```powerfx
Patch(
    PurchaseOrders,
    galPurchaseOrders.Selected,
    {
        OrderStatus: {Value: "Approved"}
    }
)
```
