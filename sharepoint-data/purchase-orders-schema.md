
# PurchaseOrders — SharePoint List Schema

## 1. Purpose
Stores purchase orders for construction materials and tracks supplier, material, construction site, ordered quantity, delivery dates, received quantity, and order status.

## 2. SharePoint List
List Name: PurchaseOrders

## 3. Columns

| Column Name | SharePoint Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| PurchaseOrderID | Single line of text | Yes |
| SupplierID | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| SiteID | Single line of text | Yes |
| OrderedQuantity | Number | Yes |
| UnitPrice | Currency | Yes |
| OrderDate | Date only | Yes |
| ExpectedDeliveryDate | Date only | Yes |
| ReceivedQuantity | Number | Yes |
| OrderStatus | Choice | Yes |
| Notes | Multiple lines of text | No |

## 4. OrderStatus Choices
- Draft
- Pending
- Approved
- Partially Received
- Received
- Cancelled

## 5. Actual Sample Records

| Title | PurchaseOrderID | SupplierID | MaterialID | SiteID | OrderedQuantity | UnitPrice | OrderDate | ExpectedDeliveryDate | ReceivedQuantity | OrderStatus | Notes |
|---|---|---|---|---|---:|---:|---|---|---:|---|---|
| PO - Cement - Riverside Heights | PO001 | SUP001 | MAT001 | SITE001 | 300 | 380 | 2026-12-01 | 2026-12-15 | 300 | Received | Sample order for cement supply. |
| PO - Steel - Greenfield Residency | PO002 | SUP002 | MAT002 | SITE002 | 8 | 62000 | 2026-12-03 | 2026-12-20 | 4 | Partially Received | Partial delivery recorded; balance is pending. |
| PO - Bricks - Metro Commercial Complex | PO003 | SUP003 | MAT003 | SITE003 | 5000 | 8 | 2026-12-05 | 2026-12-18 | 0 | Approved | Approved; delivery not yet received. |
| PO - River Sand - Riverside Heights | PO004 | SUP004 | MAT004 | SITE001 | 250 | 55 | 2026-12-06 | 2026-12-16 | 0 | Pending | Awaiting approval. |
| PO - Concrete - Greenfield Residency | PO005 | SUP005 | MAT006 | SITE002 | 20 | 5500 | 2026-12-07 | 2026-12-22 | 20 | Received | Full delivery received. |
| PO - Floor Tiles - Lakeview Villa Project | PO006 | SUP006 | MAT007 | SITE005 | 80 | 650 | 2026-12-08 | 2026-12-24 | 0 | Draft | Draft order; not yet submitted. |
| PO - Wall Paint - Metro Commercial Complex | PO007 | SUP007 | MAT008 | SITE003 | 50 | 280 | 2026-12-09 | 2026-12-19 | 0 | Cancelled | Sample cancelled order. |
| PO - PVC Pipes - Sunrise Industrial Park | PO008 | SUP008 | MAT010 | SITE004 | 100 | 180 | 2026-12-10 | 2026-12-28 | 0 | Approved | Approved order; delivery pending. |

## 6. Business Rules

1. PurchaseOrderID must be unique.
2. One purchase order represents one material for one construction site.
3. SupplierID must match an existing supplier.
4. MaterialID must match an existing material.
5. SiteID must match an existing construction site.
6. New purchase orders should use active suppliers, materials, and sites.
7. OrderedQuantity must be greater than zero.
8. ReceivedQuantity must be zero or greater.
9. ReceivedQuantity must never exceed OrderedQuantity.
10. ReceivedQuantity starts at zero for a new purchase order.
11. Partially received orders use Partially Received status.
12. Fully received orders use Received status.
13. Cancelled purchase orders must not accept new receipts.

## 7. Stock Receipt Rules

When materials are physically received against a purchase order:

1. Update ReceivedQuantity.
2. Create a corresponding Stock In transaction in StockTransactions.
3. Use the matching MaterialID and SiteID.
4. Record only the newly received quantity in the Stock In transaction.
5. Prevent duplicate recording of the same physical receipt.

Do not add PurchaseOrders.ReceivedQuantity separately to available stock. StockTransactions already records the physical receipt.

## 8. Relationships

- SupplierID → Suppliers.SupplierID
- MaterialID → Materials.MaterialID
- SiteID → ConstructionSites.SiteID

All relationships use text IDs. No SharePoint Lookup columns are used.

## 9. Power Apps Notes

Read order status:

```powerfx
OrderStatus.Value
```

Patch order status:

```powerfx
Patch(
    PurchaseOrders,
    galPurchaseOrders.Selected,
    {
        OrderStatus: {Value: "Approved"}
    }
)
```

## 10. Sample Data Note

The sample purchase order prices are indicative INR values from the original sample sheet. Confirm actual supplier prices before operational use.
