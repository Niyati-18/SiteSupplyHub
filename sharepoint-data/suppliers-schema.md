
# Suppliers — SharePoint List Schema

## 1. Purpose
Stores supplier details used for purchasing construction materials.

## 2. SharePoint List
List Name: Suppliers

## 3. Columns

| Column Name | SharePoint Type | Required |
|---|---|---|
| Title | Single line of text | Yes |
| SupplierID | Single line of text | Yes |
| ContactPerson | Single line of text | Yes |
| PhoneNumber | Single line of text | Yes |
| Email | Single line of text | No |
| Address | Multiple lines of text | Yes |
| City | Single line of text | Yes |
| SupplierStatus | Choice | Yes |

## 4. SupplierStatus Choices
- Active
- Inactive

## 5. Actual Sample Records

| Title | SupplierID | ContactPerson | PhoneNumber | Email | Address | City | SupplierStatus |
|---|---|---|---|---|---|---|---|
| Shree Buildmart Supplies | SUP001 | Rakesh Patel | +91 90000 00001 | rakesh.patel@example.com | Sample Address, Makarpura Industrial Area | Vadodara | Active |
| Gujarat Steel Traders | SUP002 | Amit Shah | +91 90000 00002 | amit.shah@example.com | Sample Address, Nandesari Industrial Area | Vadodara | Active |
| Sai Bricks and Blocks | SUP003 | Kiran Prajapati | +91 90000 00003 | kiran.prajapati@example.com | Sample Address, Ajwa Road | Vadodara | Active |
| RiverStone Aggregates | SUP004 | Mahesh Solanki | +91 90000 00004 | mahesh.solanki@example.com | Sample Address, Waghodia Road | Vadodara | Active |
| PrimeMix Concrete | SUP005 | Nilesh Desai | +91 90000 00005 | nilesh.desai@example.com | Sample Address, Savli GIDC | Vadodara | Active |
| Urban Tiles and Surfaces | SUP006 | Pooja Mehta | +91 90000 00006 | pooja.mehta@example.com | Sample Address, Old Padra Road | Vadodara | Active |
| ColorCoat Paints | SUP007 | Harsh Joshi | +91 90000 00007 | harsh.joshi@example.com | Sample Address, Gotri Road | Vadodara | Active |
| ElectroPlumb Distributors | SUP008 | Neha Rao | +91 90000 00008 | neha.rao@example.com | Sample Address, Karelibaug | Vadodara | Active |

## 6. Business Rules

1. SupplierID must be unique.
2. Only Active suppliers can be selected for new purchase orders.
3. Inactive suppliers must not be available for new purchase orders.
4. Existing purchase orders must retain their original SupplierID.
5. Suppliers with purchase order history should not be deleted.
6. SupplierStatus must use one of the configured Choice values.

## 7. Relationships

Suppliers.SupplierID is referenced by:

- PurchaseOrders.SupplierID

This is a text-based relationship. No SharePoint Lookup column is used.

## 8. Power Apps Notes

Read status:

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

Update status:

```powerfx
Patch(
    Suppliers,
    galSuppliers.Selected,
    {
        SupplierStatus: {Value: "Inactive"}
    }
)
```

## 9. Sample Data Disclaimer

The supplier names, contact names, phone numbers, email addresses, and addresses are fictional sample values from the original sample-data sheet.

Phone numbers and example.com email addresses are placeholders and must be replaced with verified details before operational use.
