
# Materials — SharePoint List Schema

## 1. Purpose
Stores all construction materials managed by SiteSupplyHub, including their categories, measurement units, opening stock, reorder levels, prices, and active status.

## 2. SharePoint List
List Name: Materials

## 3. Columns

| Column Name | SharePoint Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| MaterialID | Single line of text | Yes |
| Category | Choice | Yes |
| Unit | Choice | Yes |
| OpeningStock | Number | Yes |
| ReorderLevel | Number | Yes |
| UnitPrice | Currency | Yes |
| IsActive | Yes/No | Yes |

## 4. Category Choices
- Cement
- Steel
- Bricks and Blocks
- Sand and Aggregate
- Concrete
- Tiles and Flooring
- Paint and Finishing
- Electrical
- Plumbing
- Other

## 5. Unit Choices
- Bags
- Kilograms
- Metric Tons
- Cubic Feet
- Cubic Meters
- Pieces
- Liters
- Boxes
- Units

## 6. Actual Sample Records

| Title | MaterialID | Category | Unit | OpeningStock | ReorderLevel | UnitPrice | IsActive |
|---|---|---|---|---:|---:|---:|---|
| OPC Cement 50kg | MAT001 | Cement | Bags | 500 | 100 | 380 | Yes |
| TMT Steel Bars 12mm | MAT002 | Steel | Metric Tons | 20 | 5 | 62000 | Yes |
| Red Clay Bricks | MAT003 | Bricks and Blocks | Pieces | 10000 | 2000 | 8 | Yes |
| River Sand | MAT004 | Sand and Aggregate | Cubic Feet | 500 | 100 | 55 | Yes |
| Coarse Aggregate | MAT005 | Sand and Aggregate | Cubic Feet | 400 | 100 | 45 | Yes |
| Ready Mix Concrete | MAT006 | Concrete | Cubic Meters | 50 | 10 | 5500 | Yes |
| Ceramic Floor Tiles | MAT007 | Tiles and Flooring | Boxes | 200 | 40 | 650 | Yes |
| Interior Wall Paint | MAT008 | Paint and Finishing | Liters | 100 | 20 | 280 | Yes |
| PVC Electrical Conduit | MAT009 | Electrical | Pieces | 300 | 50 | 65 | Yes |
| PVC Plumbing Pipes | MAT010 | Plumbing | Pieces | 250 | 50 | 180 | Yes |

## 7. Business Rules

1. MaterialID must be unique.
2. OpeningStock represents the initial stock quantity.
3. Do not create a CurrentStock column.
4. Available stock is calculated using:

   OpeningStock + Stock In + Stock Return - Stock Out

5. Low stock means available stock is greater than zero and less than or equal to ReorderLevel.
6. Out of stock means available stock is zero or less.
7. Only active materials can be selected for new purchase orders and material requests.
8. Materials with historical transactions should not be deleted.
9. Use IsActive = false to deactivate a material.
10. Stock changes must be recorded through StockTransactions.

## 8. Relationships

Materials.MaterialID is referenced by:

- PurchaseOrders.MaterialID
- MaterialRequests.MaterialID
- StockTransactions.MaterialID

All relationships use Single line of text IDs. No SharePoint Lookup columns are used.

## 9. Power Apps Notes

- IsActive is a Boolean field. Do not use .Value.
- Category and Unit are Choice fields.
- Read Choice values using Category.Value and Unit.Value.
- Patch Choice values using {Value: "Choice"}.
- UnitPrice represents the indicative price per measurement unit in INR.
