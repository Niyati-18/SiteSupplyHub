
# Inventory Design - SiteSupplyHub

## Screen Name
scrMaterialInventory

## Design Objective

Create a professional inventory management interface that allows users to monitor construction materials, available quantities, reorder levels, and stock movements.

The screen should make it easy to identify materials that require restocking.

## Overall Layout

Structure:

1. Navigation sidebar.
2. Page header.
3. Inventory summary cards.
4. Search and filter toolbar.
5. Material inventory table.
6. Material details panel.
7. Add/Edit material form.

## 1. Navigation Sidebar

Use the same navigation design as the Dashboard.

Highlight Material Inventory as the selected screen.

## 2. Page Header

Display:
- Title: Material Inventory.
- Subtitle: Manage materials and monitor stock availability.
- Add Material button.
- Refresh button.

## 3. Inventory Summary Cards

Display four KPI cards.

### Total Materials
- Icon: Boxes.
- Count of active materials.

### Total Available Stock
- Icon: Package.
- Total available stock across active materials.

### Low Stock Items
- Icon: Alert Triangle.
- Count of active materials with available stock above zero and less than or equal to ReorderLevel.

### Out of Stock
- Icon: Package X.
- Count of active materials with available stock equal to zero.

Use consistent card styling with the dashboard.

## 4. Search and Filter Toolbar

Place the search bar and filters above the inventory table.

Controls:
- Search by Material Name or MaterialID.
- Category dropdown.
- Stock Status dropdown.
- Active/Inactive filter.

Category choices:
- Cement.
- Steel.
- Bricks and Blocks.
- Sand and Aggregate.
- Concrete.
- Tiles and Flooring.
- Paint and Finishing.
- Electrical.
- Plumbing.
- Other.

Stock Status choices:
- All.
- In Stock.
- Low Stock.
- Out of Stock.

Design:
- Search bar should occupy the largest area.
- Filters should have consistent heights.
- Use clear labels and icons.
- Provide a reset filters action.

## 5. Material Inventory Table

Use a structured table-style layout.

Columns:

| Column | Display |
|---|---|
| MaterialID | Material identifier |
| Title | Material name |
| Category | Material category |
| Unit | Measurement unit |
| Available Stock | Calculated quantity |
| ReorderLevel | Minimum stock level |
| UnitPrice | Price per unit |
| Stock Status | Calculated status |
| IsActive | Active or Inactive |

Do not include Description or CurrentStock columns.

Table features:
- Search and filtering.
- Sorting.
- Clear row separation.
- Consistent column alignment.
- View Details action.
- Edit action.

## 6. Stock Status Design

Use clear status badges.

Out of Stock:
- Red badge.
- Display when available stock = 0.

Low Stock:
- Amber badge.
- Display when available stock > 0 and <= ReorderLevel.

In Stock:
- Green badge.
- Display when available stock > ReorderLevel.

## 7. Material Details Panel

Use a right-side panel or a separate details screen.

Display:
- Material Name.
- MaterialID.
- Category.
- Unit.
- OpeningStock.
- Available Stock.
- ReorderLevel.
- UnitPrice.
- IsActive.
- Stock Status.

Below the material details, display recent stock movements.

Transaction history:
- TransactionID.
- SiteID.
- TransactionType.
- Quantity.
- TransactionDate.

## 8. Add Material Form

Use a clean form with clearly grouped fields.

Fields:
- Title.
- MaterialID.
- Category.
- Unit.
- OpeningStock.
- ReorderLevel.
- UnitPrice.
- IsActive.

Use dropdown controls for Category and Unit.

Default IsActive to true.

Do not add:
- Description.
- CurrentStock.

## 9. Edit Material Form

Allow editing:
- Title.
- Category.
- Unit.
- ReorderLevel.
- UnitPrice.
- IsActive.

Keep MaterialID read-only after creation.

OpeningStock should be protected from casual changes after stock transactions exist.

## 10. Stock Calculation Visualization

Available Stock:

OpeningStock + Stock In + Stock Return - Stock Out.

Use:
- Materials.OpeningStock.
- StockTransactions.Quantity.
- StockTransactions.TransactionType.

Stock In increases stock.

Stock Out decreases stock.

Stock Return increases stock.

For overall inventory, aggregate transactions across sites and include transactions with blank SiteID.

Do not add PurchaseOrders.ReceivedQuantity to stock again.

## Color Palette

Use the shared SiteSupplyHub palette:

- Navy: #172B4D.
- Dark Blue: #203B63.
- Accent Blue: #3B82F6.
- Background: #F4F6FA.
- White: #FFFFFF.
- Text: #1F2937.
- Secondary Text: #64748B.
- Border: #E2E8F0.

Status colors:
- Green: #16A34A.
- Amber: #F59E0B.
- Red: #DC2626.

## Typography

Use Segoe UI or Aptos.

- Page title: 24-28 px.
- KPI values: 26-30 px.
- Table headings: 12-14 px.
- Table content: 13-14 px.
- Form labels: 12-13 px.

## Interaction Guidelines

- Add Material opens the creation form.
- Edit opens the selected material record.
- View Details opens the material details panel.
- Refresh reloads Materials and StockTransactions.
- Filters update the material table.
- Saving a material should display success or error feedback.
- Do not allow negative OpeningStock or ReorderLevel.

## Responsive Behavior

Desktop:
- KPI cards in one row.
- Full inventory table.
- Details panel on the right.

Tablet:
- Two-column KPI layout.
- Compact table.

Mobile:
- Single-column cards.
- Compact material cards or horizontally scrollable table.
- Details displayed on a separate screen or panel.

## Final Design Goal

The inventory screen should feel like a professional warehouse and construction inventory system.

Users must be able to identify stock shortages quickly and manage material information without manually changing available stock.
