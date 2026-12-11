# SiteSupplyHub

**Construction Material Management System**

SiteSupplyHub is a Power Apps Canvas application designed to manage construction materials, suppliers, purchase orders, material requests, stock transactions, and construction sites through a centralized management system.

The application uses Microsoft SharePoint Lists as its backend and Power Fx for application logic.

## Project Objectives

- Manage construction materials and inventory.
- Maintain supplier information.
- Create and track purchase orders.
- Manage material requests from construction sites.
- Record stock movements.
- Monitor construction site information.
- Generate reports and inventory analytics.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Power Apps | Canvas application |
| Microsoft SharePoint | Data storage |
| Power Fx | Application formulas and business logic |
| Power Automate | Optional workflow automation |
| GitHub | Project documentation and development references |

## Repository Structure

SiteSupplyHub/
├── app-screens/
├── design-previews/
├── powerfx-formulas/
├── sharepoint-data/
├── yaml-templates/
├── README.md
├── SKILL.md
├── app-requirements.md
├── data-model.md
├── design-guidelines.md
└── design-styles.md

## SharePoint Data Sources

The application uses six SharePoint Lists:

1. Materials
2. Suppliers
3. ConstructionSites
4. PurchaseOrders
5. MaterialRequests
6. StockTransactions

All relationships between lists are maintained using text-based IDs rather than SharePoint Lookup columns.

## Application Screens

| Screen | Purpose |
|---|---|
| scrDashboard | Overall application overview |
| scrMaterialInventory | Material and stock management |
| scrSupplierManagement | Supplier management |
| scrPurchaseManagement | Purchase order management |
| scrMaterialRequests | Material request management |
| scrStockTransactions | Stock movement tracking |
| scrSiteManagement | Construction site management |
| scrReports | Reports and analytics |

## Core Inventory Calculation

Available stock is calculated dynamically:

Available Stock = Opening Stock + Stock In + Stock Return - Stock Out

The application does not use a manually maintained CurrentStock column.

## Important Business Rules

- MaterialID, SupplierID, SiteID, and transaction IDs must be unique within their respective lists.
- Only active materials can be selected for new operational records.
- Only active suppliers can be selected for new purchase orders.
- Only active construction sites can be selected for new operational records.
- Stock Out transactions must not cause negative inventory.
- Purchase receipts must create Stock In transactions.
- Fulfilled material requests must create Stock Out transactions.
- PurchaseOrders.ReceivedQuantity is a tracking value and must not be counted again in inventory calculations.
- Historical records must remain available.

## Development Approach

1. Finalize SharePoint Lists and sample data.
2. Maintain screen specifications and design references.
3. Define Power Fx formulas.
4. Build the Canvas application.
5. Connect all six SharePoint data sources.
6. Implement and validate business logic.
7. Test all screens and workflows.
8. Prepare reports and application documentation.

## Project Status

The SharePoint lists, screen specifications, design previews, YAML reference templates, and repository documentation are being prepared for the Canvas app development phase.

## Important Note

YAML files in this repository are reference templates for AI-assisted development. They are not guaranteed to be directly importable Power Apps source files. All Power Fx formulas and controls must be validated in Power Apps.
