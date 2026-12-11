
# Purchase Management Screen – SiteSupplyHub

## 1. Screen Overview

Screen Name: scrPurchaseManagement

Purpose:
The Purchase Management screen manages the procurement of construction materials from registered suppliers.

Users can create purchase orders, select suppliers, add materials, track order status, and monitor purchasing expenses.

## 2. Screen Layout

### A. Header
- Screen title: Purchase Management
- Subtitle: Manage material purchases and supplier orders.
- Create Purchase Order button
- Refresh button

### B. Summary Cards

Display:

1. Total Purchase Orders
   - Total number of purchase orders.

2. Pending Orders
   - Orders awaiting delivery or receipt.

3. Completed Orders
   - Orders for which all ordered quantities have been received.

4. Total Purchase Value
   - Total value of purchase orders.

### C. Search and Filters

Provide:
- Search by Purchase Order ID.
- Search by Supplier Name.
- Filter by Order Status.
- Filter by Order Date.
- Sort by latest purchase date.

### D. Purchase Order Table

Display:

- Purchase Order ID
- Supplier Name
- Order Date
- Expected Delivery Date
- Total Amount
- Order Status
- Actions

Actions:
- View Details
- Edit (only when permitted)
- Cancel (only when permitted)

### E. Create Purchase Order Form

Fields:

- Supplier
- Material
- Order Quantity
- Unit Price
- Order Date
- Expected Delivery Date
- Notes

Calculated field:
- Total Amount = Order Quantity × Unit Price

Buttons:
- Submit Purchase Order
- Cancel

### F. Purchase Order Details

When a purchase order is selected, display:

- Purchase Order ID
- Supplier Information
- Material Information
- Ordered Quantity
- Received Quantity
- Remaining Quantity
- Unit Price
- Total Amount
- Order Date
- Expected Delivery Date
- Order Status

## 3. Data Sources

SharePoint lists:

- PurchaseOrders
- Suppliers
- Materials
- StockTransactions

## 4. Business Logic

- Generate a unique Purchase Order ID.
- Only active suppliers can be selected.
- Only active materials can be selected.
- Ordered quantity must be greater than zero.
- Unit price cannot be negative.
- Expected delivery date cannot be earlier than order date.
- Calculate the total amount automatically.
- Record received quantities through StockTransactions.
- Update the purchase order status based on received quantity.
- Do not add received quantities to stock twice.
- Prevent editing or cancellation of completed orders.

## 5. Purchase Order Status

Use the following statuses:

- Draft
- Pending
- Partially Received
- Completed
- Cancelled

Status rules:

- Pending: No material has been received.
- Partially Received: Some, but not all, ordered material has been received.
- Completed: All ordered material has been received.
- Cancelled: Purchase order has been cancelled.

## 6. User Interface Guidelines

- Use a professional procurement-management layout.
- Display purchase orders in a table.
- Highlight order statuses.
- Use orange for Pending.
- Use blue for Partially Received.
- Use green for Completed.
- Use grey for Draft and Cancelled.
- Use clear purchase order forms.

## 7. Functional Requirements

- Create purchase orders.
- View purchase order details.
- Search and filter purchase orders.
- Calculate purchase value automatically.
- Track received and remaining quantities.
- Update purchase order status.
- Display supplier purchase history.
- Navigate to related stock transactions.
- Refresh purchase information.

## 8. Important Rules

- Use existing SharePoint lists only.
- Do not create separate purchase receipt lists.
- Use StockTransactions to record received materials.
- Maintain relationships using Supplier ID and Material ID.
- Never increase available stock directly from the purchase order form.
- Stock must increase only when a receipt transaction is recorded.
