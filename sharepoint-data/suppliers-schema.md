
# Suppliers — SharePoint List Schema

## Purpose
Stores supplier information used for construction material purchasing.

## SharePoint List Name
Suppliers

## Columns

| Column Name | SharePoint Type | Required | Description |
|---|---|---|---|
| Title | Single line of text | Yes | Supplier name |
| SupplierID | Single line of text | Yes | Unique supplier identifier |
| ContactPerson | Single line of text | Yes | Supplier contact person |
| PhoneNumber | Single line of text | Yes | Supplier contact number |
| Email | Single line of text | No | Supplier email address |
| Address | Multiple lines of text | Yes | Supplier address |
| City | Single line of text | Yes | Supplier city |
| SupplierStatus | Choice | Yes | Supplier operational status |

## SupplierStatus Choices

- Active
- Inactive

## Sample Data Information

The SharePoint list contains 8 supplier records.

SupplierID range:

- SUP001
- SUP002
- SUP003
- SUP004
- SUP005
- SUP006
- SUP007
- SUP008

All eight sample suppliers were created with SupplierStatus = Active.

The exact supplier names, contact details, addresses, and phone numbers must match the original supplier sample-data sheet.

## Business Rules

1. SupplierID must be unique.
2. New purchase orders can only use active suppliers.
3. Inactive suppliers must not be available for new purchase orders.
4. Existing purchase orders must retain their original SupplierID.
5. Supplier records should not be deleted if they are referenced by purchase orders.
6. SupplierStatus must contain one of the defined Choice values.

## Relationships

Suppliers is related to PurchaseOrders through:

- Suppliers.SupplierID
- PurchaseOrders.SupplierID

This is a text-based relationship. No SharePoint Lookup column is used.

## Power Apps Notes

Read supplier status using:

```powerfx
SupplierStatus.Value
```

Get active suppliers:

```powerfx
Filter(
    Suppliers,
    SupplierStatus.Value = "Active"
)
```

Update supplier status:

```powerfx
Patch(
    Suppliers,
    galSuppliers.Selected,
    {
        SupplierStatus: {Value: "Inactive"}
    }
)
```
