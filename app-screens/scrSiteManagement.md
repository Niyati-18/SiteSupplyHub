
# Site Management Screen – SiteSupplyHub

## 1. Screen Overview

Screen Name: scrSiteManagement

Purpose:
The Site Management screen manages construction projects and their associated locations.

Users can register construction sites, assign site engineers, view project details, and monitor material requests and stock transactions for each site.

## 2. Screen Layout

### A. Header
- Screen title: Site Management
- Subtitle: Manage construction projects and site information.
- Add Site button
- Refresh button

### B. Summary Cards

Display:

1. Total Sites
   - Total registered construction sites.

2. Active Sites
   - Sites currently under construction.

3. Completed Sites
   - Sites where construction work is completed.

4. On-Hold Sites
   - Sites where construction work is temporarily stopped.

### C. Search and Filters

Provide:
- Search by Site Name.
- Search by Site ID.
- Filter by Project Status.
- Filter by Location.
- Sort by Site Name.

### D. Construction Site Table

Display:

- Site ID
- Site Name
- Project Location
- Site Engineer
- Start Date
- Expected Completion Date
- Project Status
- Actions

Actions:
- View Details
- Edit
- Delete (only when permitted)

### E. Add Construction Site Form

Fields:

- Site Name
- Project Location
- Site Engineer Name
- Site Engineer Email
- Start Date
- Expected Completion Date
- Project Status

Buttons:
- Save Site
- Cancel

### F. Site Details

When a site is selected, display:

- Site ID
- Site Name
- Project Location
- Site Engineer
- Contact Email
- Start Date
- Expected Completion Date
- Project Status
- Total Material Requests
- Pending Material Requests
- Total Stock Issued
- Recent Stock Transactions

## 3. Data Sources

SharePoint lists:

- ConstructionSites
- MaterialRequests
- StockTransactions
- PurchaseOrders

## 4. Business Logic

- Generate a unique Site ID.
- Site name and location are mandatory.
- Site engineer information must be captured.
- Expected completion date cannot be earlier than start date.
- Project status must be selected from predefined choices.
- Only active construction sites should be selectable for new material requests.
- Display material requests and stock transactions related to the selected site.
- Do not delete sites with existing requests or stock transactions.
- Refresh site information after updates.

## 5. Project Status

Use the following statuses:

- Active
- Completed
- On Hold
- Cancelled

Status rules:

- Active: Construction work is ongoing.
- Completed: Construction work has finished.
- On Hold: Construction work is temporarily stopped.
- Cancelled: Construction project has been cancelled.

## 6. User Interface Guidelines

- Use a professional project-management interface.
- Display construction sites in a clean table.
- Use clear project status indicators.
- Use green for Active.
- Use blue for Completed.
- Use orange for On Hold.
- Use grey for Cancelled.
- Keep site details organized and readable.

## 7. Functional Requirements

- Add construction sites.
- Edit site information.
- Search and filter sites.
- View site details.
- Display site-specific material requests.
- Display site-specific stock transactions.
- Show project status.
- Refresh site records.

## 8. Important Rules

- Use the existing ConstructionSites list.
- Do not create additional project lists.
- Maintain relationships using Site ID.
- Do not allow new requests for inactive sites.
- Preserve historical site transactions and requests.
- Do not hardcode construction site records.
