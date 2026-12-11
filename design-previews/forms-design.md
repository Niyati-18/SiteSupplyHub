
# Forms Design - SiteSupplyHub

## Design Objective

Create a consistent form design system for all data-entry and editing screens in SiteSupplyHub.

All forms should be professional, easy to understand, visually consistent, and include proper validation.

## General Form Structure

Every form should follow this structure:

1. Form header.
2. Short description.
3. Input fields.
4. Validation messages.
5. Primary and secondary actions.

## Form Layout

Use:
- White form background.
- Rounded corners.
- Subtle border or shadow.
- Consistent field spacing.
- Clear field labels.
- Helpful placeholder text.
- Required field indicators.

Use two-column layouts on desktop where appropriate.

Use one-column layouts on smaller screens.

## 1. Material Form

SharePoint List: Materials

Fields:

| Field | Control | Required |
|---|---|---|
| Title | Text Input | Yes |
| MaterialID | Text Input | Yes |
| Category | Dropdown | Yes |
| Unit | Dropdown | Yes |
| OpeningStock | Number Input | Yes |
| ReorderLevel | Number Input | Yes |
| UnitPrice | Currency Input | Yes |
| IsActive | Toggle | Yes |

Category options:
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

Unit options:
- Bags
- Kilograms
- Metric Tons
- Cubic Feet
- Cubic Meters
- Pieces
- Liters
- Boxes
- Units

Validation:
- Title is required.
- MaterialID must be unique.
- OpeningStock must be >= 0.
- ReorderLevel must be >= 0.
- UnitPrice must be >= 0.

Do not include Description or CurrentStock.

## 2. Supplier Form

SharePoint List: Suppliers

Fields:

| Field | Control | Required |
|---|---|---|
| Title | Text Input | Yes |
| SupplierID | Text Input | Yes |
| ContactPerson | Text Input | Yes |
| PhoneNumber | Text Input | Yes |
| Email | Text Input | No |
| Address | Multiline Text Input | Yes |
| City | Text Input | Yes |
| SupplierStatus | Dropdown | Yes |

SupplierStatus options:
- Active
- Inactive

Validation:
- Title is required.
- SupplierID must be unique.
- ContactPerson is required.
- PhoneNumber is required.
- Address is required.
- City is required.
- Email must be valid if entered.

## 3. Purchase Order Form

SharePoint List: PurchaseOrders

Fields:

| Field | Control | Required |
|---|---|---|
| Title | Text Input | Yes |
| PurchaseOrderID | Text Input | Yes |
| SupplierID | Dropdown | Yes |
| MaterialID | Dropdown | Yes |
| SiteID | Dropdown | Yes |
| OrderedQuantity | Number Input | Yes |
| UnitPrice | Currency Input | Yes |
| OrderDate | Date Picker | Yes |
| ExpectedDeliveryDate | Date Picker | Yes |
| ReceivedQuantity | Number Input | Yes |
| OrderStatus | Dropdown | Yes |
| Notes | Multiline Text Input | No |

OrderStatus options:
- Draft
- Pending
- Approved
- Partially Received
- Received
- Cancelled

Form behavior:
- Supplier dropdown shows active suppliers.
- Material dropdown shows active materials.
- Site dropdown shows active construction sites.
- Default ReceivedQuantity = 0.
- Default OrderStatus = Draft.
- UnitPrice can be prefilled from the selected material.

Validation:
- PurchaseOrderID must be unique.
- OrderedQuantity must be greater than zero.
- UnitPrice must be >= 0.
- ReceivedQuantity must be >= 0.
- ReceivedQuantity cannot exceed OrderedQuantity.
- ExpectedDeliveryDate cannot be earlier than OrderDate.

## 4. Material Request Form

SharePoint List: MaterialRequests

Fields:

| Field | Control | Required |
|---|---|---|
| Title | Text Input | Yes |
| RequestID | Text Input | Yes |
| MaterialID | Dropdown | Yes |
| SiteID | Dropdown | Yes |
| RequestedQuantity | Number Input | Yes |
| RequestDate | Date Picker | Yes |
| RequiredDate | Date Picker | Yes |
| RequestedBy | Text Input | Yes |
| RequestStatus | Dropdown | Yes |

RequestStatus options:
- Pending
- Approved
- Rejected
- Fulfilled
- Cancelled

Form behavior:
- Material dropdown shows active materials.
- Site dropdown shows active sites.
- Default RequestDate = Today().
- Default RequestStatus = Pending.

Validation:
- RequestID must be unique.
- RequestedQuantity must be greater than zero.
- RequiredDate cannot be earlier than RequestDate.
- RequestedBy is required.

Do not include:
- ApprovedBy.
- ApprovalDate.
- ManagerComments.

## 5. Stock Transaction Form

SharePoint List: StockTransactions

Fields:

| Field | Control | Required |
|---|---|---|
| Title | Text Input | Yes |
| TransactionID | Text Input | Yes |
| MaterialID | Dropdown | Yes |
| SiteID | Dropdown | No |
| TransactionType | Dropdown | Yes |
| Quantity | Number Input | Yes |
| TransactionDate | Date Picker | Yes |

TransactionType options:
- Stock In
- Stock Out
- Stock Return

Form behavior:
- Material dropdown shows active materials.
- Site dropdown shows active sites.
- SiteID can be blank for central inventory transactions.
- Default TransactionDate = Today().
- Generate a unique TransactionID.

Validation:
- TransactionID must be unique.
- MaterialID is required.
- Quantity must be greater than zero.
- Stock Out cannot exceed available stock.

Do not include:
- ReferenceID.
- Remarks.
- RecordedBy.

## 6. Construction Site Form

SharePoint List: ConstructionSites

Fields:

| Field | Control | Required |
|---|---|---|
| Title | Text Input | Yes |
| SiteID | Text Input | Yes |
| Location | Multiline Text Input | Yes |
| SiteEngineer | Text Input | Yes |
| SiteEngineerEmail | Text Input | No |
| StartDate | Date Picker | Yes |
| ExpectedCompletionDate | Date Picker | Yes |
| ProjectStatus | Dropdown | Yes |

ProjectStatus options:
- Active
- Completed
- On Hold
- Cancelled

Validation:
- Title is required.
- SiteID must be unique.
- Location is required.
- SiteEngineer is required.
- ExpectedCompletionDate cannot be earlier than StartDate.
- SiteEngineerEmail must be valid if entered.

## General Validation Design

Use:
- Red validation text below invalid fields.
- Clear required-field indicators.
- Input borders to indicate invalid values.
- Helpful error messages.
- Disable Save when required fields are invalid where practical.
- Confirmation dialogs for important actions.

Example messages:
- "This field is required."
- "This ID already exists."
- "Quantity must be greater than zero."
- "Received quantity cannot exceed ordered quantity."
- "Available stock is insufficient."

## Form Buttons

Primary:
- Save.
- Submit.
- Approve.
- Fulfill.

Secondary:
- Cancel.
- Reset.
- Close.

Button design:
- Primary buttons use accent blue.
- Destructive actions use red.
- Secondary actions use neutral styling.
- Use consistent button heights and corner radius.

## Success and Error Feedback

After successful save:
- Display a success notification.
- Close the form or return to the previous screen.
- Refresh the relevant data.

After failure:
- Keep the form open.
- Display an understandable error message.
- Do not clear entered information.

## Power Apps Implementation Notes

- Use EditForm and NewForm where appropriate.
- Use SubmitForm for standard forms.
- Use Patch for custom actions and related-list updates.
- Use ResetForm after successful submission when appropriate.
- Use exact SharePoint column names.
- Use Choice records when writing Choice fields.
- Use `.Value` when reading Choice values.
- Match text IDs directly; do not assume Lookup columns.
- Validate duplicate IDs before submission.

## Final Design Goal

All forms should look and behave like parts of one professional application.

The user should be able to enter information quickly, understand validation errors, and complete actions without confusion.
