# Dashboard Power Fx Formulas

## Purpose
The dashboard provides an overview of material inventory, suppliers,
construction sites, purchase orders, and pending material requests.

Data sources:
- Materials
- Suppliers
- ConstructionSites
- PurchaseOrders
- MaterialRequests
- StockTransactions

---

## 1. Screen OnVisible

Property: scrDashboard.OnVisible

```powerfx
Refresh(Materials);
Refresh(Suppliers);
Refresh(ConstructionSites);
Refresh(PurchaseOrders);
Refresh(MaterialRequests);
Refresh(StockTransactions)
