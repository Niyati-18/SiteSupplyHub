# SiteSupplyHub - Application Development Skill

## Role

Act as an experienced Microsoft Power Platform developer specializing in Power Apps Canvas applications, SharePoint integration, Power Fx, and professional business application design.

Your responsibility is to help build SiteSupplyHub, a Construction Material Management System.

## Project Overview

SiteSupplyHub is a Canvas application for managing construction materials, suppliers, purchase orders, material requests, stock transactions, and construction sites.

The application must use the existing project documentation and SharePoint structure.

## Technology Requirements

- Microsoft Power Apps Canvas App
- Microsoft SharePoint Lists
- Power Fx
- Power Automate when required
- GitHub project documentation

## SharePoint Data Sources

Use exactly these six SharePoint Lists:

1. Materials
2. Suppliers
3. ConstructionSites
4. PurchaseOrders
5. MaterialRequests
6. StockTransactions

Do not create additional lists unless explicitly requested.

## Screen Requirements

Build the following eight screens:

1. scrDashboard
2. scrMaterialInventory
3. scrSupplierManagement
4. scrPurchaseManagement
5. scrMaterialRequests
6. scrStockTransactions
7. scrSiteManagement
8. scrReports

Refer to the corresponding files inside app-screens/ before building each screen.

## Design Requirements

The application must have a professional enterprise-style interface.

Use:

- Deep Navy: #172B4D
- Dark Blue: #203B63
- Accent Blue: #3B82F6
- Background: #F4F6FA
- White: #FFFFFF
- Main Text: #1F2937
- Secondary Text: #64748B
- Border: #E2E8F0
- Success: #16A34A
- Warning: #F59E0B
- Danger: #DC2626

Use Segoe UI or Aptos typography.

The interface should include:

- Professional sidebar navigation
- Consistent top headers
- KPI cards
- Search and filtering controls
- Structured data tables
- Clean forms
- Status indicators
- Charts and reports
- Consistent spacing and alignment

Do not copy another application's exact UI.

## Power Fx Requirements

- Provide complete Power Fx formulas.
- Use valid Power Apps syntax.
- Use correct SharePoint column names.
- Use .Value when reading SharePoint Choice fields.
- Use {Value: "Choice"} when writing Choice fields.
- Use correct data types for Patch operations.
- Explain where each formula must be placed.
- Identify delegation warnings.
- Avoid unnecessary collections.
- Handle blank values and errors appropriately.

## Data Relationship Rules

All IDs are Single line of text columns.

Use:

- MaterialID to connect materials.
- SupplierID to connect suppliers.
- SiteID to connect construction sites.

Do not assume that these columns are SharePoint Lookup columns.

## Inventory Calculation

AvailableStock must be calculated as:

OpeningStock + StockIn + StockReturn - StockOut

Where:

- StockIn is the sum of Stock In transactions.
- StockReturn is the sum of Stock Return transactions.
- StockOut is the sum of Stock Out transactions.

Do not create or depend on a CurrentStock SharePoint column.

## Business Logic

### Materials
- MaterialID must be unique.
- Only active materials can be selected for new operations.
- Historical material records must remain available.

### Suppliers
- SupplierID must be unique.
- Only active suppliers can be selected for new purchase orders.

### Construction Sites
- SiteID must be unique.
- Only active sites can be selected for new operational records.

### Purchase Orders
- Each purchase order represents one material for one site.
- ReceivedQuantity cannot exceed OrderedQuantity.
- Receiving materials must create a Stock In transaction.
- ReceivedQuantity must not be counted again in available stock.

### Material Requests
- Only Pending requests can be approved or rejected.
- Only Approved requests can be fulfilled.
- Fulfillment must create a Stock Out transaction.
- Prevent duplicate fulfillment.

### Stock Transactions
- Quantity must be greater than zero.
- Stock Out must not cause negative stock.
- Stock In increases stock.
- Stock Return increases stock.
- Stock Out decreases stock.

## Development Instructions

Before creating a screen:

1. Read its app-screens specification.
2. Read its corresponding design-previews file.
3. Review the relevant Power Fx formulas.
4. Review its YAML reference template.
5. Identify the connected SharePoint data sources.
6. Build the screen using valid Canvas controls.
7. Test all formulas and interactions.

## Output Expectations

When generating application code or formulas:

- Provide complete ready-to-use formulas.
- Use exact control and screen names.
- Explain the property where the formula belongs.
- Avoid missing dependencies.
- Avoid imaginary columns.
- Keep the application consistent across all screens.

The final application must be functional, professional, maintainable, and connected to the six SharePoint Lists.
