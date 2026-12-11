
# Materials — SharePoint List Schema

## Purpose
Stores the construction materials managed by SiteSupplyHub.

## SharePoint List Name
Materials

## Columns

| Column Name | SharePoint Type | Required | Description |
|---|---|---|---|
| Title | Single line of text | Yes | Material name |
| MaterialID | Single line of text | Yes | Unique material identifier |
| Category | Choice | Yes | Material category |
| Unit | Choice | Yes | Measurement unit |
| OpeningStock | Number | Yes | Initial available stock |
| ReorderLevel | Number | Yes | Minimum stock threshold |
| UnitPrice | Currency | Yes | Price per unit |
| IsActive | Yes/No | Yes | Indicates whether material is active |

## Category Choices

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

## Unit Choices

- Bags
- Kilograms
- Metric Tons
- Cubic Feet
- Cubic Meters
- Pieces
- Liters
- Boxes
- Units

## Sample Records

| MaterialID | Title | Category | Unit | OpeningStock | ReorderLevel | UnitPrice | IsActive |
|---|---|---|---|---:|---:|---:|---|
| MAT001 | OPC Cement 50kg | Cement | Bags | 500 | 100 | 380 | Yes |
| MAT002 | TMT Steel Bars 12mm | Steel | Metric Tons | 20 | 5 | 62000 | Yes |
| MAT003 | Red Clay Bricks | Bricks and Blocks | Pieces | 10000 | 2000 | 8 | Yes |
| MAT004 | River Sand | Sand and Aggregate | Cubic Feet | 500 | 100 | 55 | Yes |
| MAT005 | Coarse Aggregate | Sand and Aggregate | Cubic Feet | 400 | 100 | 45 | Yes |
| MAT006 | Ready Mix Concrete | Concrete | Cubic Meters | 50 | 10 | 5500 | Yes |
| MAT007 | Ceramic Floor Tiles | Tiles and Flooring | Boxes | 200 | 40 | 650 | Yes |
| MAT008 | Interior Wall Paint | Paint and Finishing | Liters | 100 | 20 | 280 | Yes |
| MAT009 | PVC Electrical Conduit | Electrical | Pieces | 300 | 50 | 65 | Yes |
| MAT010 | PVC Plumbing Pipes | Plumbing | Pieces | 250 | 50 | 180 | Yes |

## Business Rules

1. MaterialID must be unique.
2. Materials must not be physically deleted when transaction history exists.
3. Use IsActive = false to deactivate a material.
4. Only active materials can be selected for new purchase orders and material requests.
5. Do not create a CurrentStock column.
6. OpeningStock represents the initial stock quantity.
7. Available stock is calculated as:

   OpeningStock + Stock In + Stock Return - Stock Out

8. Low stock means available stock is greater than zero and less than or equal to ReorderLevel.
9. Out of stock means available stock is zero or less.
10. Stock changes must be recorded through StockTransactions.

## Relationships

Materials is related to other lists through MaterialID:

- PurchaseOrders.MaterialID
- MaterialRequests.MaterialID
- StockTransactions.MaterialID

These are text-based relationships. No SharePoint Lookup columns are used.

## Power Apps Notes

- IsActive is a Boolean field.
- Category is a Choice field.
- Unit is a Choice field.
- Use Category.Value and Unit.Value when reading Choice values.
- Use {Value: "Choice"} when patching Choice fields.
