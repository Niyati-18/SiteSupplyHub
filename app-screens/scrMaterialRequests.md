
# Material Requests Screen – SiteSupplyHub

## 1. Screen Overview

Screen Name: scrMaterialRequests

Purpose:
The Material Requests screen allows construction site engineers to request materials required for their projects.

Managers can review requests, approve or reject them, and monitor request fulfilment.

## 2. Screen Layout

### A. Header
- Screen title: Material Requests
- Subtitle: Manage construction site material requirements.
- New Request button
- Refresh button

### B. Summary Cards

Display:

1. Total Requests
   - Total number of material requests.

2. Pending Requests
   - Requests awaiting approval.

3. Approved Requests
   - Requests approved by managers.

4. Rejected Requests
   - Requests rejected by managers.

### C. Search and Filters

Provide:
- Search by Request ID.
- Search by Material Name.
- Filter by Construction Site.
- Filter by Request Status.
- Filter by Request Date.

### D. Material Request Table

Display:

- Request ID
- Material Name
- Construction Site
- Requested Quantity
- Request Date
- Required Date
- Requested By
- Request Status
- Actions

Actions:
- View Details
- Approve
- Reject
- Edit (only when permitted)

### E. New Material Request Form

Fields:

- Construction Site
- Material
- Requested Quantity
- Required Date
- Request Notes

Automatically populated:
- Request ID
- Request Date
- Requested By
- Initial Request Status

Buttons:
- Submit Request
- Cancel

### F. Request Details

When a request is selected, display:

- Request ID
- Material Name
- Construction Site
- Requested Quantity
- Request Date
- Required Date
- Requested By
- Request Status
- Approved By
- Approval Date
- Manager Comments

## 3. Data Sources

SharePoint lists:

- MaterialRequests
- Materials
- ConstructionSites
- StockTransactions

## 4. Business Logic

- Generate a unique Request ID.
- Material and construction site are mandatory.
- Requested quantity must be greater than zero.
- Required date cannot be earlier than request date.
- Automatically capture the request date.
- Automatically capture the requesting user's identity.
- New requests must start with Pending status.
- Managers can approve or reject pending requests.
- Approved requests become eligible for material issue.
- Rejected requests cannot be issued.
- Do not reduce stock when a request is submitted or approved.
- Reduce stock only when the material is actually issued.
- Prevent repeated approval or rejection of an already processed request.

## 5. Request Status

Use the following statuses:

- Pending
- Approved
- Rejected
- Fulfilled
- Cancelled

Status rules:

- Pending: Waiting for manager approval.
- Approved: Manager has approved the request.
- Rejected: Manager has rejected the request.
- Fulfilled: Requested materials have been issued.
- Cancelled: Request has been cancelled.

## 6. User Interface Guidelines

- Use a professional request-management interface.
- Display requests in a table.
- Make approval and rejection actions easy to identify.
- Use orange for Pending.
- Use green for Approved.
- Use red for Rejected.
- Use blue for Fulfilled.
- Use grey for Cancelled.

## 7. Functional Requirements

- Submit material requests.
- View request details.
- Search and filter requests.
- Approve pending requests.
- Reject pending requests.
- Display approval information.
- Navigate to material issue transactions.
- Refresh request information.

## 8. Important Rules

- Use existing SharePoint lists only.
- Do not create a separate approval list.
- Maintain relationships using Material ID and Site ID.
- Only approved requests can be issued.
- Approval must not automatically change stock.
- Stock changes must be recorded through StockTransactions.
