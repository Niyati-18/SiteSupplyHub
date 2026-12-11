
# Navigation Design - SiteSupplyHub

## Design Objective

Create a consistent navigation system for SiteSupplyHub that allows users to move between all eight application screens easily.

The navigation should feel like a professional enterprise construction management application.

## Navigation Structure

Use a vertical left-side navigation sidebar on desktop.

Application name:
SiteSupplyHub

Navigation items:

| Label | Screen Name | Icon |
|---|---|---|
| Dashboard | scrDashboard | Layout Dashboard |
| Material Inventory | scrMaterialInventory | Boxes |
| Supplier Management | scrSupplierManagement | Truck |
| Purchase Management | scrPurchaseManagement | Shopping Cart |
| Material Requests | scrMaterialRequests | Clipboard List |
| Stock Transactions | scrStockTransactions | Arrow Left Right |
| Site Management | scrSiteManagement | Building |
| Reports | scrReports | Chart Bar |

## 1. Sidebar Design

Position:
- Fixed on the left side of the application.
- Full available screen height.
- Consistent width.

Suggested width:
- Expanded: 240 px.
- Collapsed: 72 px.

Appearance:
- Background: #172B4D.
- Navigation text: #FFFFFF.
- Secondary text: #CBD5E1.
- Selected item background: #29466F.
- Selected item accent: #60A5FA.

## 2. Sidebar Header

Display:
- Application logo or icon.
- SiteSupplyHub name.
- Optional small subtitle: Material Management.

Keep the header visually separate from navigation items.

## 3. Navigation Items

Each item should contain:
- Icon.
- Screen label.
- Optional tooltip when sidebar is collapsed.

Interaction:
- Clicking an item navigates to the corresponding screen.
- The current screen is visually highlighted.
- Hover state slightly changes the background.
- Use consistent spacing and alignment.

## 4. Top Header

The top header should appear across all screens.

Display:
- Current screen title.
- Short screen subtitle where appropriate.
- Current date.
- Refresh action where appropriate.
- User profile icon or user information.

Appearance:
- White background.
- Subtle bottom border.
- Consistent height.
- Comfortable horizontal padding.

## 5. Navigation Behavior

Use Power Apps Navigate() to move between screens.

Expected navigation mapping:

Dashboard:
Navigate(scrDashboard)

Material Inventory:
Navigate(scrMaterialInventory)

Supplier Management:
Navigate(scrSupplierManagement)

Purchase Management:
Navigate(scrPurchaseManagement)

Material Requests:
Navigate(scrMaterialRequests)

Stock Transactions:
Navigate(scrStockTransactions)

Site Management:
Navigate(scrSiteManagement)

Reports:
Navigate(scrReports)

Use the same navigation component or consistent control structure across all screens.

## 6. Active Screen Indicator

The currently selected navigation item must be visually distinct.

Example:
- Dashboard selected: Dashboard item highlighted.
- Inventory selected: Material Inventory item highlighted.
- Reports selected: Reports item highlighted.

The active indicator should update automatically when the user navigates to another screen.

## 7. Mobile and Tablet Navigation

Desktop:
- Expanded sidebar by default.
- Optional collapse control.

Tablet:
- Collapsible sidebar.
- Show icons and labels when expanded.

Mobile:
- Compact navigation.
- Use a navigation menu or drawer.
- Ensure all eight screens remain accessible.
- Do not hide essential navigation actions.

## 8. Navigation Color System

Use the shared SiteSupplyHub palette.

- Sidebar: #172B4D.
- Sidebar selected item: #29466F.
- Accent: #3B82F6.
- Active indicator: #60A5FA.
- Header: #FFFFFF.
- Main background: #F4F6FA.
- Main text: #1F2937.
- Secondary text: #64748B.
- Border: #E2E8F0.

## 9. Power Apps Implementation Notes

- Create consistent navigation controls across all eight screens.
- Use Navigate() with the exact screen names.
- Use a variable such as varCurrentScreen if needed for active navigation styling.
- Set the current screen variable when navigating.
- Use reusable components where supported.
- Avoid duplicating inconsistent navigation designs.
- Ensure navigation works after renaming screens.

## 10. User Experience Guidelines

- Navigation labels must be clear.
- Icons should be recognizable.
- Active screen must be easy to identify.
- Avoid unnecessary animation.
- Keep navigation responsive.
- Use tooltips when labels are hidden.
- Maintain the same navigation placement on every screen.

## Final Design Goal

SiteSupplyHub should provide a consistent navigation experience across all eight screens.

Users should always know where they are and be able to reach any major application feature quickly.
