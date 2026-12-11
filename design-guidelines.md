# SiteSupplyHub - Design Guidelines

## 1. Design Philosophy

SiteSupplyHub must have a professional, modern, enterprise-style interface suitable for construction material management.

The interface should be:

- Clean
- Professional
- Consistent
- Easy to navigate
- Data-focused
- Visually balanced
- User-friendly

Avoid unnecessary decorative elements and overcrowded layouts.

## 2. Application Layout

Use a consistent application structure across all eight screens.

### Sidebar

The sidebar should contain:

- Application logo and name
- Dashboard
- Material Inventory
- Supplier Management
- Purchase Management
- Material Requests
- Stock Transactions
- Site Management
- Reports

The active screen should have a clear visual indicator.

### Top Header

The header should contain:

- Current page title
- Short page description
- User information where available
- Refresh action where useful
- Relevant screen-level actions

### Main Content

The main content area should use:

- KPI cards
- Tables
- Search controls
- Filters
- Forms
- Charts
- Status indicators

## 3. Dashboard Guidelines

The dashboard should provide an overview of the entire system.

Include:

- Total active materials
- Active suppliers
- Active sites
- Pending purchase orders
- Pending material requests
- Low-stock materials
- Inventory overview
- Recent purchase orders
- Recent requests
- Recent stock transactions

Use a balanced grid layout.

## 4. Data Table Guidelines

All data tables should:

- Have clear column headings.
- Use consistent row heights.
- Support search where appropriate.
- Support relevant filters.
- Display status badges.
- Include useful row actions.
- Avoid excessive column widths.
- Provide empty-state messages.
- Support scrolling when necessary.

## 5. Form Guidelines

Forms should use:

- Clear field labels.
- Consistent input heights.
- Appropriate spacing.
- Required-field indicators.
- Dropdowns for Choice fields.
- Date pickers for date fields.
- Numeric inputs for quantities and prices.
- Clear validation messages.

Group related fields logically.

## 6. KPI Card Guidelines

KPI cards should:

- Display one main metric.
- Include a descriptive label.
- Use simple icons.
- Maintain consistent dimensions.
- Use subtle borders or shadows.
- Avoid unnecessary gradients.

## 7. Status Indicators

Use consistent status colors.

| Status | Color |
|---|---|
| Active | #16A34A |
| Completed | #16A34A |
| Approved | #16A34A |
| Pending | #F59E0B |
| On Hold | #F59E0B |
| Low Stock | #F59E0B |
| Rejected | #DC2626 |
| Cancelled | #DC2626 |
| Out of Stock | #DC2626 |
| In Stock | #16A34A |

## 8. Navigation Guidelines

- Keep navigation consistent across screens.
- Highlight the active navigation item.
- Use meaningful icons.
- Avoid unnecessary nested navigation.
- Provide a clear way to return to the dashboard.

## 9. Chart Guidelines

Use charts only when they communicate useful information.

Recommended charts:

- Stock by material category.
- Stock movement analysis.
- Purchase order status.
- Purchase value by supplier.
- Material requests by status.
- Site activity overview.

Charts should have clear titles, labels, and readable values.

## 10. Responsive Design

Design screens to work across supported Power Apps layouts.

Use:

- Flexible containers.
- Consistent spacing.
- Appropriate widths.
- Scrolling for large tables.
- Responsive card arrangements where supported.

## 11. Accessibility

- Use readable font sizes.
- Maintain sufficient color contrast.
- Do not rely only on colors to communicate status.
- Provide descriptive control labels.
- Use meaningful icons.
- Ensure important actions are easy to identify.

## 12. Consistency Rules

All screens must follow the same:

- Color palette
- Typography
- Navigation structure
- Header style
- Card design
- Table style
- Form design
- Spacing system
- Button style

The final application should feel like one unified product.
