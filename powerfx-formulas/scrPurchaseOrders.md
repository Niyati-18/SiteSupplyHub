- recPOBg:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      Height: =Parent.Height
      Width: =Parent.Width
- recPOSide:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(23, 43, 77, 1)
      Height: =Parent.Height
      Width: =230
- lblPOBrand:
    Control: Label@2.5.1
    Properties:
      Color: =Color.White
      FontWeight: =FontWeight.Bold
      Height: =36
      Size: =20
      Text: ="SiteSupplyHub"
      Width: =205
      X: =20
      Y: =24
- lblPOBrandSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(180, 195, 215, 1)
      Height: =25
      Size: =9
      Text: ="CONSTRUCTION MANAGEMENT"
      Width: =205
      X: =20
      Y: =62
- lblPONavSection:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(148, 163, 184, 1)
      FontWeight: =FontWeight.Bold
      Height: =24
      Size: =9
      Text: ="WORKSPACE"
      Width: =190
      X: =22
      Y: =100
- btnPNavDashboard:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrDashboard_1, ScreenTransition.None)
      Text: ="  Dashboard"
      Width: =210
      X: =10
      Y: =132
- btnPNavMaterials:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrMaterials, ScreenTransition.None)
      Text: ="  Materials"
      Width: =210
      X: =10
      Y: =180
- btnPNavSuppliers:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrSuppliers, ScreenTransition.None)
      Text: ="  Suppliers"
      Width: =210
      X: =10
      Y: =228
- btnPNavSites:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrSites, ScreenTransition.None)
      Text: ="  Construction Sites"
      Width: =210
      X: =10
      Y: =276
- btnPNavPO:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(59, 130, 246, 1)
      Height: =42
      HoverFill: =RGBA(59, 130, 246, 1)
      OnSelect: =Select(btnPORefresh)
      Text: ="  Purchase Orders"
      Width: =210
      X: =10
      Y: =324
- btnPNavRequests:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Notify("Material Requests screen will be connected next.", NotificationType.Information)
      Text: ="  Material Requests"
      Width: =210
      X: =10
      Y: =372
- btnPNavTransactions:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Notify("Stock Transactions screen will be connected next.", NotificationType.Information)
      Text: ="  Stock Transactions"
      Width: =210
      X: =10
      Y: =420
- btnPNavReports:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Notify("Reports screen will be connected next.", NotificationType.Information)
      Text: ="  Reports"
      Width: =210
      X: =10
      Y: =468
- lblPOSideFooter:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(148, 163, 184, 1)
      Height: =30
      Size: =8
      Text: ="SiteSupplyHub | Inventory Workspace"
      Width: =205
      X: =15
      Y: =Parent.Height - 45
- lblPOPageTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =42
      Size: =26
      Text: ="Purchase Orders"
      Width: =400
      X: =260
      Y: =18
- lblPOPageSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =28
      Size: =11
      Text: =If(varDataLoaded, "Showing " & CountRows(galPO.AllItems) & " of " & CountRows(colPurchaseOrders) & " purchase orders", "Loading purchase orders...")
      Width: =500
      X: =262
      Y: =60
- lblPOLastRefresh:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      Height: =28
      Size: =10
      Text: =If(IsBlank(varLastRefresh), "Not refreshed yet", "Updated " & Text(varLastRefresh, "hh:mm AM/PM"))
      Width: =200
      X: =700
      Y: =32
- btnPORefresh:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =Color.White
      DisabledFill: =RGBA(100, 116, 139, 1)
      DisplayMode: =If(varIsLoading, DisplayMode.Disabled, DisplayMode.Edit)
      Fill: =RGBA(23, 43, 77, 1)
      Height: =38
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: |-
        =If(
            !varIsLoading,
            Set(varIsLoading, true);
            IfError(
                Refresh(Materials);
                Refresh(Suppliers);
                Refresh(ConstructionSites);
                Refresh(PurchaseOrders);
                Refresh(MaterialRequests);
                Refresh(StockTransactions);

                ClearCollect(colMaterials, Materials);
                ClearCollect(colSuppliers, Suppliers);
                ClearCollect(colSites, ConstructionSites);
                ClearCollect(colPurchaseOrders, PurchaseOrders);
                ClearCollect(colRequests, MaterialRequests);
                ClearCollect(colTransactions, StockTransactions);

                ClearCollect(
                    colInventory,
                    ForAll(
                        colMaterials As M,
                        With(
                            {
                                StockInQty: Sum(
                                    Filter(
                                        colTransactions,
                                        MaterialID = M.MaterialID &&
                                        TransactionType.Value = "Stock In"
                                    ),
                                    Quantity
                                ),
                                StockReturnQty: Sum(
                                    Filter(
                                        colTransactions,
                                        MaterialID = M.MaterialID &&
                                        TransactionType.Value = "Stock Return"
                                    ),
                                    Quantity
                                ),
                                StockOutQty: Sum(
                                    Filter(
                                        colTransactions,
                                        MaterialID = M.MaterialID &&
                                        TransactionType.Value = "Stock Out"
                                    ),
                                    Quantity
                                )
                            },
                            With(
                                {
                                    FinalStock:
                                        Coalesce(M.OpeningStock, 0) +
                                        Coalesce(StockInQty, 0) +
                                        Coalesce(StockReturnQty, 0) -
                                        Coalesce(StockOutQty, 0)
                                },
                                {
                                    MaterialID: M.MaterialID,
                                    Title: M.Title,
                                    Category: M.Category,
                                    Unit: M.Unit,
                                    OpeningStock: Coalesce(M.OpeningStock, 0),
                                    ReorderLevel: Coalesce(M.ReorderLevel, 0),
                                    UnitPrice: Coalesce(M.UnitPrice, 0),
                                    IsActive: M.IsActive,
                                    StockIn: Coalesce(StockInQty, 0),
                                    StockReturn: Coalesce(StockReturnQty, 0),
                                    StockOut: Coalesce(StockOutQty, 0),
                                    AvailableStock: FinalStock,
                                    StockStatus:
                                        If(
                                            FinalStock <= 0,
                                            "Out of Stock",
                                            FinalStock <= Coalesce(M.ReorderLevel, 0),
                                            "Low Stock",
                                            "In Stock"
                                        )
                                }
                            )
                        )
                    )
                );

                Set(varLastRefresh, Now());
                Set(varDataLoaded, true);
                Set(varIsLoading, false),

                Set(varIsLoading, false);
                Set(varDataLoaded, false);
                Notify("Data loading failed. " & FirstError.Message, NotificationType.Error)
            )
        )
      Text: =If(varIsLoading, "Loading...", "Refresh Data")
      Width: =150
      X: =915
      Y: =27
- btnAddPO:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(245, 158, 11, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      HoverFill: =RGBA(217, 119, 6, 1)
      OnSelect: |-
        =Set(varPOEditMode, false);
        Set(varPOFormError, "");
        Set(varPOCancelArm, false);
        Set(varNewPOID, "PO" & Text(Coalesce(Max(colPurchaseOrders, Value(Right(PurchaseOrderID, 3))), 0) + 1, "000"));
        Reset(ddPOFormStatus);
        Reset(ddPOSupplier);
        Reset(ddPOMaterial);
        Reset(ddPOSite);
        Reset(txtPOQty);
        Reset(txtPOPrice);
        Reset(dpPOOrderDate);
        Reset(dpPODelivery);
        Set(varShowPOForm, true)
      Text: ="+ Add PO"
      Width: =230
      X: =1100
      Y: =27
- recPOCardTotal:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =260
      Y: =100
- barPOCardTotal:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(37, 99, 235, 1)
      Height: =72
      Width: =6
      X: =260
      Y: =100
- lblPOCardTotalTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Total Purchase Orders"
      Width: =230
      X: =278
      Y: =106
- lblPOCardTotalValue:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =22
      Text: =If(varDataLoaded, Text(CountRows(colPurchaseOrders)), "-")
      Width: =230
      X: =278
      Y: =130
- recPOCardOpen:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =532
      Y: =100
- barPOCardOpen:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(124, 58, 237, 1)
      Height: =72
      Width: =6
      X: =532
      Y: =100
- lblPOCardOpenTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Open Orders"
      Width: =230
      X: =550
      Y: =106
- lblPOCardOpenValue:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =22
      Text: =If(varDataLoaded, Text(CountRows(Filter(colPurchaseOrders, OrderStatus.Value = "Pending" || OrderStatus.Value = "Approved" || OrderStatus.Value = "Partially Received"))), "-")
      Width: =230
      X: =550
      Y: =130
- recPOCardAwait:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =804
      Y: =100
- barPOCardAwait:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(245, 158, 11, 1)
      Height: =72
      Width: =6
      X: =804
      Y: =100
- lblPOCardAwaitTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Awaiting Approval"
      Width: =230
      X: =822
      Y: =106
- lblPOCardAwaitValue:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(217, 119, 6, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =22
      Text: =If(varDataLoaded, Text(CountRows(Filter(colPurchaseOrders, OrderStatus.Value = "Pending"))), "-")
      Width: =230
      X: =822
      Y: =130
- recPOCardValue:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =1076
      Y: =100
- barPOCardValue:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(22, 163, 74, 1)
      Height: =72
      Width: =6
      X: =1076
      Y: =100
- lblPOCardValueTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Open Value (still to receive)"
      Width: =230
      X: =1094
      Y: =106
- lblPOCardValueValue:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(22, 101, 52, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =20
      Text: =If(varDataLoaded, "Rs. " & Text(Sum(Filter(colPurchaseOrders, OrderStatus.Value = "Pending" || OrderStatus.Value = "Approved" || OrderStatus.Value = "Partially Received"), (OrderedQuantity - Coalesce(ReceivedQuantity, 0)) * Coalesce(UnitPrice, 0)), "#,##0"), "-")
      Width: =230
      X: =1094
      Y: =130
- txtPOSearch:
    Control: Classic/TextInput@2.3.2
    Properties:
      HintText: ="Search PO ID, material, site, supplier ID"
      Size: =11
      Width: =460
      X: =260
      Y: =186
- ddPOStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: =colPOStatusList
      Items.Value: =Value
      Size: =11
      Width: =230
      X: =735
      Y: =186
- btnPOReset:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: |-
        =Reset(txtPOSearch);
        Reset(ddPOStatus)
      Text: ="Reset Filters"
      Width: =150
      X: =980
      Y: =186
- recPOPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =510
      Width: =1070
      X: =260
      Y: =240
- recPOHeader:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(241, 245, 249, 1)
      Height: =34
      Width: =1070
      X: =260
      Y: =240
- lblPOHdrPO:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="PURCHASE ORDER"
      Width: =185
      X: =273
      Y: =246
- lblPOHdrSupplier:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="SUPPLIER AND MATERIAL"
      Width: =215
      X: =463
      Y: =246
- lblPOHdrSite:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="SITE"
      X: =683
      Y: =246
- lblPOHdrReceived:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="RECEIVED"
      Width: =120
      X: =840
      Y: =246
- lblPOHdrValue:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="VALUE"
      Width: =105
      X: =965
      Y: =246
- lblPOHdrStatus:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="STATUS"
      Width: =105
      X: =1080
      Y: =246
- lblPOHdrAction:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="ACTION"
      Width: =130
      X: =1190
      Y: =246
- galPO:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =468
      Items: |-
        =SortByColumns(
            Filter(
                colPurchaseOrders,
                Len(txtPOSearch.Text) = 0 ||
                txtPOSearch.Text in PurchaseOrderID ||
                txtPOSearch.Text in Title ||
                txtPOSearch.Text in SupplierID ||
                txtPOSearch.Text in MaterialID ||
                txtPOSearch.Text in SiteID,
                Coalesce(ddPOStatus.Selected.Value, "All Status") = "All Status" ||
                OrderStatus.Value = ddPOStatus.Selected.Value
            ),
            "PurchaseOrderID",
            SortOrder.Descending
        )
      TemplatePadding: =2
      TemplateSize: =60
      Width: =1060
      X: =265
      Y: =278
    Children:
      - lblPORowID:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =11
            Text: =ThisItem.PurchaseOrderID
            Width: =185
            X: =8
            Y: =8
      - lblPORowDue:
          Control: Label@2.5.1
          Properties:
            Color: =If(!IsBlank(ThisItem.ExpectedDeliveryDate) && ThisItem.ExpectedDeliveryDate < Today() && (ThisItem.OrderStatus.Value = "Draft" || ThisItem.OrderStatus.Value = "Pending" || ThisItem.OrderStatus.Value = "Approved" || ThisItem.OrderStatus.Value = "Partially Received"), RGBA(185, 28, 28, 1), RGBA(100, 116, 139, 1))
            Height: =20
            Size: =9
            Text: =If(IsBlank(ThisItem.ExpectedDeliveryDate), "No delivery date", "Due " & Text(ThisItem.ExpectedDeliveryDate, "dd mmm yyyy"))
            Width: =185
            X: =8
            Y: =32
      - lblPORowSupplier:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            Height: =24
            Size: =10
            Text: =Coalesce(LookUp(colSuppliers, SupplierID = ThisItem.SupplierID).Title, ThisItem.SupplierID)
            Width: =215
            X: =198
            Y: =8
      - lblPORowMaterial:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Title, ThisItem.MaterialID)
            Width: =215
            X: =198
            Y: =32
      - lblPORowSite:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            Height: =24
            Size: =10
            Text: =Coalesce(LookUp(colSites, SiteID = ThisItem.SiteID).Title, ThisItem.SiteID)
            X: =418
            Y: =8
      - lblPORowOrdered:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =If(IsBlank(ThisItem.OrderDate), "-", "Ordered " & Text(ThisItem.OrderDate, "dd mmm yyyy"))
            X: =418
            Y: =32
      - lblPORowQty:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =10
            Text: =If(Mod(Coalesce(ThisItem.ReceivedQuantity, 0), 1) = 0, Text(Coalesce(ThisItem.ReceivedQuantity, 0), "#,##0"), Text(Coalesce(ThisItem.ReceivedQuantity, 0), "#,##0.00")) & " / " & If(Mod(Coalesce(ThisItem.OrderedQuantity, 0), 1) = 0, Text(Coalesce(ThisItem.OrderedQuantity, 0), "#,##0"), Text(Coalesce(ThisItem.OrderedQuantity, 0), "#,##0.00")) & " " & Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Unit.Value, "")
            Width: =125
            X: =575
            Y: =8
      - recPORowBarBg:
          Control: Rectangle@2.3.0
          Properties:
            Fill: =RGBA(226, 232, 240, 1)
            Height: =6
            Width: =110
            X: =580
            Y: =40
      - recPORowBar:
          Control: Rectangle@2.3.0
          Properties:
            Fill: =If(Coalesce(ThisItem.ReceivedQuantity, 0) >= Coalesce(ThisItem.OrderedQuantity, 0), RGBA(22, 163, 74, 1), RGBA(59, 130, 246, 1))
            Height: =6
            Width: =110 * Min(1, Coalesce(ThisItem.ReceivedQuantity, 0) / Max(1, Coalesce(ThisItem.OrderedQuantity, 0)))
            X: =580
            Y: =40
      - lblPORowValue:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =10
            Text: ="Rs. " & Text(Coalesce(ThisItem.OrderedQuantity, 0) * Coalesce(ThisItem.UnitPrice, 0), "#,##0")
            Width: =105
            X: =700
            Y: =17
      - lblPORowStatus:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Center
            Color: =Switch(ThisItem.OrderStatus.Value, "Draft", RGBA(71, 85, 105, 1), "Pending", RGBA(29, 78, 216, 1), "Approved", RGBA(109, 40, 217, 1), "Partially Received", RGBA(146, 64, 14, 1), "Received", RGBA(22, 101, 52, 1), "Cancelled", RGBA(153, 27, 27, 1), RGBA(71, 85, 105, 1))
            Fill: =Switch(ThisItem.OrderStatus.Value, "Draft", RGBA(226, 232, 240, 1), "Pending", RGBA(219, 234, 254, 1), "Approved", RGBA(237, 233, 254, 1), "Partially Received", RGBA(254, 243, 199, 1), "Received", RGBA(220, 252, 231, 1), "Cancelled", RGBA(254, 226, 226, 1), RGBA(226, 232, 240, 1))
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =9
            Text: =ThisItem.OrderStatus.Value
            Width: =105
            X: =815
            Y: =17
      - btnPORowEdit:
          Control: Classic/Button@2.2.0
          Properties:
            BorderThickness: =0
            Color: =Color.White
            DisabledFill: =RGBA(203, 213, 225, 1)
            DisplayMode: =If(Coalesce(ThisItem.ReceivedQuantity, 0) = 0 && (ThisItem.OrderStatus.Value = "Draft" || ThisItem.OrderStatus.Value = "Pending" || ThisItem.OrderStatus.Value = "Approved"), DisplayMode.Edit, DisplayMode.Disabled)
            Fill: =RGBA(23, 43, 77, 1)
            Height: =32
            HoverFill: =RGBA(45, 78, 128, 1)
            OnSelect: |-
              =Set(varPOEditMode, true);
              Set(varPOEditID, ThisItem.PurchaseOrderID);
              Set(varPOEditRec, ThisItem);
              Set(varPOFormError, "");
              Set(varPOCancelArm, false);
              Reset(ddPOFormStatus);
              Reset(ddPOSupplier);
              Reset(ddPOMaterial);
              Reset(ddPOSite);
              Reset(txtPOQty);
              Reset(txtPOPrice);
              Reset(dpPOOrderDate);
              Reset(dpPODelivery);
              Set(varShowPOForm, true)
            Size: =10
            Text: ="Edit"
            Width: =52
            X: =925
            Y: =14
      - btnPORowAction:
          Control: Classic/Button@2.2.0
          Properties:
            BorderThickness: =0
            Color: =Color.White
            DisabledFill: =RGBA(203, 213, 225, 1)
            DisplayMode: =If(ThisItem.OrderStatus.Value = "Received" || ThisItem.OrderStatus.Value = "Cancelled", DisplayMode.Disabled, DisplayMode.Edit)
            Fill: =RGBA(22, 163, 74, 1)
            Height: =32
            HoverFill: =RGBA(21, 128, 61, 1)
            OnSelect: |-
              =Switch(
                  ThisItem.OrderStatus.Value,
                  "Draft",
                  IfError(
                      Patch(PurchaseOrders, LookUp(PurchaseOrders, PurchaseOrderID = ThisItem.PurchaseOrderID), {OrderStatus: {Value: "Pending"}});
                      Select(btnPORefresh);
                      Notify(ThisItem.PurchaseOrderID & " submitted for approval.", NotificationType.Success),
                      Notify("Could not update the order. " & FirstError.Message, NotificationType.Error)
                  ),
                  "Pending",
                  IfError(
                      Patch(PurchaseOrders, LookUp(PurchaseOrders, PurchaseOrderID = ThisItem.PurchaseOrderID), {OrderStatus: {Value: "Approved"}});
                      Select(btnPORefresh);
                      Notify(ThisItem.PurchaseOrderID & " approved.", NotificationType.Success),
                      Notify("Could not update the order. " & FirstError.Message, NotificationType.Error)
                  ),
                  "Approved",
                  Set(varRecvPO, ThisItem);
                  Set(varRecvError, "");
                  Set(varPOSaving, false);
                  Reset(txtRecvQty);
                  Reset(dpRecvDate);
                  Set(varShowRecv, true),
                  "Partially Received",
                  Set(varRecvPO, ThisItem);
                  Set(varRecvError, "");
                  Set(varPOSaving, false);
                  Reset(txtRecvQty);
                  Reset(dpRecvDate);
                  Set(varShowRecv, true)
              )
            Size: =9
            Text: =Switch(ThisItem.OrderStatus.Value, "Draft", "Submit", "Pending", "Approve", "Approved", "Receive", "Partially Received", "Receive", "-")
            Width: =66
            X: =982
            Y: =14
- lblPOEmpty:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      Size: =12
      Text: ="No purchase orders match your search or filters."
      Visible: =varDataLoaded && CountRows(galPO.AllItems) = 0
      Width: =1070
      X: =260
      Y: =380
- recPOFormDim:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(15, 32, 63, 0.55)
      Height: =Parent.Height
      Visible: =varShowPOForm
      Width: =Parent.Width
- recPOFormPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =670
      Visible: =varShowPOForm
      Width: =620
      X: =380
      Y: =40
- lblPOFormTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Size: =20
      Text: =If(varPOEditMode, "Edit Purchase Order", "New Purchase Order")
      Visible: =varShowPOForm
      Width: =560
      X: =400
      Y: =52
- lblPOFormIDCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Purchase Order ID"
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =100
- lblPOFormID:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(241, 245, 249, 1)
      FontWeight: =FontWeight.Semibold
      Height: =38
      Size: =12
      Text: =If(varPOEditMode, varPOEditID, varNewPOID)
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =124
- lblPOFormStatusCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Status"
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =100
- ddPOFormStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varPOEditMode, varPOEditRec.OrderStatus.Value, "Draft")
      Height: =38
      Items: =If(varPOEditMode, ["Draft", "Pending", "Approved"], ["Draft", "Pending"])
      Items.Value: =Value
      Size: =12
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =124
- lblPOFormSupplierCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Supplier"
      Visible: =varShowPOForm
      Width: =560
      X: =400
      Y: =176
- ddPOSupplier:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varPOEditMode, Coalesce(LookUp(colSuppliers, SupplierID = varPOEditRec.SupplierID).Title, "") & " (" & varPOEditRec.SupplierID & ")", "")
      Items: |-
        =ForAll(
            Filter(colSuppliers, SupplierStatus.Value = "Active" || (varPOEditMode && SupplierID = varPOEditRec.SupplierID)),
            {Value: Title & " (" & SupplierID & ")", Id: SupplierID, Name: Title}
        )
      Items.Value: =Value
      Size: =12
      Visible: =varShowPOForm
      Width: =560
      X: =400
      Y: =200
- lblPOFormMaterialCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Material"
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =252
- ddPOMaterial:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varPOEditMode, Coalesce(LookUp(colMaterials, MaterialID = varPOEditRec.MaterialID).Title, "") & " (" & varPOEditRec.MaterialID & ")", "")
      Items: |-
        =ForAll(
            Filter(colMaterials, IsActive = true || (varPOEditMode && MaterialID = varPOEditRec.MaterialID)),
            {Value: Title & " (" & MaterialID & ")", Id: MaterialID, Name: Title}
        )
      Items.Value: =Value
      Size: =12
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =276
- lblPOFormSiteCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Construction Site"
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =252
- ddPOSite:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varPOEditMode, Coalesce(LookUp(colSites, SiteID = varPOEditRec.SiteID).Title, "") & " (" & varPOEditRec.SiteID & ")", "")
      Items: |-
        =ForAll(
            Filter(colSites, ProjectStatus.Value <> "Completed" || (varPOEditMode && SiteID = varPOEditRec.SiteID)),
            {Value: Title & " (" & SiteID & ")", Id: SiteID, Name: Title}
        )
      Items.Value: =Value
      Size: =12
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =276
- lblPOFormQtyCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Ordered Quantity (" & Coalesce(LookUp(colMaterials, MaterialID = ddPOMaterial.Selected.Id).Unit.Value, "units") & ")"
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =328
- txtPOQty:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varPOEditMode, Text(varPOEditRec.OrderedQuantity), "1")
      Format: =TextFormat.Number
      Size: =12
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =352
- lblPOFormPriceCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Unit Price (Rs.)"
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =328
- txtPOPrice:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varPOEditMode, Text(varPOEditRec.UnitPrice), Text(Coalesce(LookUp(colMaterials, MaterialID = ddPOMaterial.Selected.Id).UnitPrice, 0)))
      Format: =TextFormat.Number
      Size: =12
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =352
- lblPOFormOrderDateCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Order Date"
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =404
- dpPOOrderDate:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: =If(varPOEditMode && !IsBlank(varPOEditRec.OrderDate), varPOEditRec.OrderDate, Today())
      Size: =12
      Visible: =varShowPOForm
      Width: =270
      X: =400
      Y: =428
- lblPOFormDeliveryCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Expected Delivery Date"
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =404
- dpPODelivery:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: =If(varPOEditMode && !IsBlank(varPOEditRec.ExpectedDeliveryDate), varPOEditRec.ExpectedDeliveryDate, DateAdd(Today(), 7, TimeUnit.Days))
      Size: =12
      Visible: =varShowPOForm
      Width: =260
      X: =700
      Y: =428
- lblPOFormTotal:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(22, 101, 52, 1)
      FontWeight: =FontWeight.Bold
      Height: =30
      Size: =14
      Text: ="Order value - Rs. " & Text(IfError(Value(txtPOQty.Text), 0) * IfError(Value(txtPOPrice.Text), 0), "#,##0.00")
      Visible: =varShowPOForm
      Width: =560
      X: =400
      Y: =484
- lblPOFormNote:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =44
      Size: =9
      Text: ="Stock is added only when you use the Receive button on the order list. Approving or editing an order never changes inventory. Orders with received stock cannot be edited."
      Visible: =varShowPOForm
      Width: =560
      X: =400
      Y: =520
- lblPOFormError:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(185, 28, 28, 1)
      FontWeight: =FontWeight.Semibold
      Height: =30
      Size: =10
      Text: =varPOFormError
      Visible: =varShowPOForm && !IsBlank(varPOFormError)
      Width: =560
      X: =400
      Y: =572
- btnPOCancelOrder:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(153, 27, 27, 1)
      Fill: =RGBA(254, 226, 226, 1)
      Height: =42
      HoverFill: =RGBA(252, 165, 165, 1)
      OnSelect: |-
        =If(
            !varPOCancelArm,
            Set(varPOCancelArm, true),
            IfError(
                Patch(PurchaseOrders, LookUp(PurchaseOrders, PurchaseOrderID = varPOEditID), {OrderStatus: {Value: "Cancelled"}});
                Set(varPOCancelArm, false);
                Set(varShowPOForm, false);
                Select(btnPORefresh);
                Notify("Purchase order cancelled.", NotificationType.Success),
                Notify("Could not cancel the order. " & FirstError.Message, NotificationType.Error)
            )
        )
      Text: =If(varPOCancelArm, "Click again to confirm", "Cancel Order")
      Visible: =varShowPOForm && varPOEditMode
      Width: =190
      X: =400
      Y: =640
- btnPOFormCancel:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      Height: =42
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: |-
        =Set(varPOCancelArm, false);
        Set(varShowPOForm, false)
      Text: ="Close"
      Visible: =varShowPOForm
      Width: =150
      X: =640
      Y: =640
- btnPOFormSave:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(22, 163, 74, 1)
      FontWeight: =FontWeight.Bold
      Height: =42
      HoverFill: =RGBA(21, 128, 61, 1)
      OnSelect: |-
        =If(
            IsBlank(ddPOSupplier.Selected.Id),
            Set(varPOFormError, "Please select a supplier."),
            IsBlank(ddPOMaterial.Selected.Id),
            Set(varPOFormError, "Please select a material."),
            IsBlank(ddPOSite.Selected.Id),
            Set(varPOFormError, "Please select a construction site."),
            !IsNumeric(txtPOQty.Text) || Value(txtPOQty.Text) <= 0,
            Set(varPOFormError, "Ordered quantity must be a number greater than 0."),
            !IsNumeric(txtPOPrice.Text) || Value(txtPOPrice.Text) < 0,
            Set(varPOFormError, "Unit price must be a number, 0 or more."),
            dpPODelivery.SelectedDate < dpPOOrderDate.SelectedDate,
            Set(varPOFormError, "Expected delivery cannot be before the order date."),
            Set(varPOFormError, "");
            IfError(
                If(
                    varPOEditMode,
                    Patch(
                        PurchaseOrders,
                        LookUp(PurchaseOrders, PurchaseOrderID = varPOEditID),
                        {
                            Title: "PO - " & ddPOMaterial.Selected.Name & " - " & ddPOSite.Selected.Name,
                            SupplierID: ddPOSupplier.Selected.Id,
                            MaterialID: ddPOMaterial.Selected.Id,
                            SiteID: ddPOSite.Selected.Id,
                            OrderedQuantity: Value(txtPOQty.Text),
                            UnitPrice: Value(txtPOPrice.Text),
                            OrderDate: dpPOOrderDate.SelectedDate,
                            ExpectedDeliveryDate: dpPODelivery.SelectedDate,
                            OrderStatus: {Value: ddPOFormStatus.Selected.Value}
                        }
                    ),
                    Patch(
                        PurchaseOrders,
                        Defaults(PurchaseOrders),
                        {
                            Title: "PO - " & ddPOMaterial.Selected.Name & " - " & ddPOSite.Selected.Name,
                            PurchaseOrderID: varNewPOID,
                            SupplierID: ddPOSupplier.Selected.Id,
                            MaterialID: ddPOMaterial.Selected.Id,
                            SiteID: ddPOSite.Selected.Id,
                            OrderedQuantity: Value(txtPOQty.Text),
                            UnitPrice: Value(txtPOPrice.Text),
                            OrderDate: dpPOOrderDate.SelectedDate,
                            ExpectedDeliveryDate: dpPODelivery.SelectedDate,
                            ReceivedQuantity: 0,
                            OrderStatus: {Value: ddPOFormStatus.Selected.Value}
                        }
                    )
                );
                Set(varShowPOForm, false);
                Select(btnPORefresh);
                Notify("Purchase order saved successfully.", NotificationType.Success),
                Notify("Could not save the purchase order. " & FirstError.Message, NotificationType.Error)
            )
        )
      Text: =If(varPOEditMode, "Save Changes", "Create Order")
      Visible: =varShowPOForm
      Width: =175
      X: =805
      Y: =640
- recRecvDim:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(15, 32, 63, 0.55)
      Height: =Parent.Height
      Visible: =varShowRecv
      Width: =Parent.Width
- recRecvPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =430
      Visible: =varShowRecv
      Width: =520
      X: =430
      Y: =130
- lblRecvTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =36
      Size: =20
      Text: ="Receive Stock"
      Visible: =varShowRecv
      Width: =480
      X: =450
      Y: =142
- lblRecvInfo1:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Semibold
      Height: =24
      Size: =12
      Text: =varRecvPO.PurchaseOrderID & " - " & Coalesce(LookUp(colMaterials, MaterialID = varRecvPO.MaterialID).Title, varRecvPO.MaterialID)
      Visible: =varShowRecv
      Width: =480
      X: =450
      Y: =182
- lblRecvInfo2:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: =Coalesce(LookUp(colSuppliers, SupplierID = varRecvPO.SupplierID).Title, varRecvPO.SupplierID) & "  to  " & Coalesce(LookUp(colSites, SiteID = varRecvPO.SiteID).Title, varRecvPO.SiteID)
      Visible: =varShowRecv
      Width: =480
      X: =450
      Y: =206
- recRecvBox1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(241, 245, 249, 1)
      Height: =62
      Visible: =varShowRecv
      X: =450
      Y: =240
- lblRecvBox1Cap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =20
      Size: =9
      Text: ="Ordered"
      Visible: =varShowRecv
      Width: =130
      X: =460
      Y: =244
- lblRecvBox1Val:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =32
      Size: =16
      Text: =Text(varRecvPO.OrderedQuantity, "#,##0.##")
      Visible: =varShowRecv
      Width: =130
      X: =460
      Y: =264
- recRecvBox2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(241, 245, 249, 1)
      Height: =62
      Visible: =varShowRecv
      X: =615
      Y: =240
- lblRecvBox2Cap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =20
      Size: =9
      Text: ="Already received"
      Visible: =varShowRecv
      Width: =130
      X: =625
      Y: =244
- lblRecvBox2Val:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =32
      Size: =16
      Text: =Text(Coalesce(varRecvPO.ReceivedQuantity, 0), "#,##0.##")
      Visible: =varShowRecv
      Width: =130
      X: =625
      Y: =264
- recRecvBox3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(220, 252, 231, 1)
      Height: =62
      Visible: =varShowRecv
      X: =780
      Y: =240
- lblRecvBox3Cap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(22, 101, 52, 1)
      Height: =20
      Size: =9
      Text: ="Remaining"
      Visible: =varShowRecv
      Width: =130
      X: =790
      Y: =244
- lblRecvBox3Val:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(22, 101, 52, 1)
      FontWeight: =FontWeight.Bold
      Height: =32
      Size: =16
      Text: =Text(varRecvPO.OrderedQuantity - Coalesce(varRecvPO.ReceivedQuantity, 0), "#,##0.##")
      Visible: =varShowRecv
      Width: =130
      X: =790
      Y: =264
- lblRecvQtyCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Quantity received now (" & Coalesce(LookUp(colMaterials, MaterialID = varRecvPO.MaterialID).Unit.Value, "units") & ")"
      Visible: =varShowRecv
      Width: =230
      X: =450
      Y: =318
- txtRecvQty:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =Text(varRecvPO.OrderedQuantity - Coalesce(varRecvPO.ReceivedQuantity, 0))
      Format: =TextFormat.Number
      Size: =12
      Visible: =varShowRecv
      Width: =230
      X: =450
      Y: =342
- lblRecvDateCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Receipt date"
      Visible: =varShowRecv
      Width: =230
      X: =700
      Y: =318
- dpRecvDate:
    Control: Classic/DatePicker@2.6.0
    Properties:
      Size: =12
      Visible: =varShowRecv
      Width: =230
      X: =700
      Y: =342
- lblRecvNote:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Size: =9
      Text: ="Confirming adds one Stock In transaction for this material and site, and updates the received quantity on the order."
      Visible: =varShowRecv
      Width: =480
      X: =450
      Y: =394
- lblRecvError:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(185, 28, 28, 1)
      FontWeight: =FontWeight.Semibold
      Size: =10
      Text: =varRecvError
      Visible: =varShowRecv && !IsBlank(varRecvError)
      Width: =480
      X: =450
      Y: =438
- btnRecvCancel:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      DisplayMode: =If(varPOSaving, DisplayMode.Disabled, DisplayMode.Edit)
      Fill: =RGBA(226, 232, 240, 1)
      Height: =42
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: =Set(varShowRecv, false)
      Text: ="Close"
      Visible: =varShowRecv
      Width: =150
      X: =590
      Y: =494
- btnRecvSave:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =Color.White
      DisabledFill: =RGBA(100, 116, 139, 1)
      DisplayMode: =If(varPOSaving, DisplayMode.Disabled, DisplayMode.Edit)
      Fill: =RGBA(22, 163, 74, 1)
      FontWeight: =FontWeight.Bold
      Height: =42
      HoverFill: =RGBA(21, 128, 61, 1)
      OnSelect: |-
        =If(
            varPOSaving,
            false,
            !IsNumeric(txtRecvQty.Text) || Value(txtRecvQty.Text) <= 0,
            Set(varRecvError, "Enter a received quantity greater than 0."),
            Value(txtRecvQty.Text) > varRecvPO.OrderedQuantity - Coalesce(varRecvPO.ReceivedQuantity, 0),
            Set(varRecvError, "The quantity is more than the remaining quantity to receive."),
            Set(varRecvError, "");
            Set(varPOSaving, true);
            Refresh(PurchaseOrders);
            ClearCollect(colTransactions, StockTransactions);
            With(
                {
                    po: LookUp(PurchaseOrders, PurchaseOrderID = varRecvPO.PurchaseOrderID),
                    q: Value(txtRecvQty.Text),
                    newTrxID: "TRX" & Text(Coalesce(Max(colTransactions, Value(Right(TransactionID, 3))), 0) + 1, "000")
                },
                If(
                    q > po.OrderedQuantity - Coalesce(po.ReceivedQuantity, 0) || po.OrderStatus.Value = "Received" || po.OrderStatus.Value = "Cancelled",
                    Set(varRecvError, "This order was changed by someone else. Close this window, refresh and try again.");
                    Set(varPOSaving, false),
                    IfError(
                        With(
                            {
                                trx: Patch(
                                    StockTransactions,
                                    Defaults(StockTransactions),
                                    {
                                        Title: po.PurchaseOrderID & " | Received " & Coalesce(LookUp(colMaterials, MaterialID = po.MaterialID).Title, po.MaterialID) & " - " & Coalesce(LookUp(colSites, SiteID = po.SiteID).Title, po.SiteID),
                                        TransactionID: newTrxID,
                                        MaterialID: po.MaterialID,
                                        SiteID: po.SiteID,
                                        TransactionType: {Value: "Stock In"},
                                        Quantity: q,
                                        TransactionDate: dpRecvDate.SelectedDate
                                    }
                                )
                            },
                            IfError(
                                Patch(
                                    PurchaseOrders,
                                    po,
                                    {
                                        ReceivedQuantity: Coalesce(po.ReceivedQuantity, 0) + q,
                                        OrderStatus: {Value: If(Coalesce(po.ReceivedQuantity, 0) + q >= po.OrderedQuantity, "Received", "Partially Received")}
                                    }
                                );
                                Set(varShowRecv, false);
                                Set(varPOSaving, false);
                                Select(btnPORefresh);
                                Notify("Receipt saved and Stock In transaction " & newTrxID & " created.", NotificationType.Success),
                                Set(varRecvError, "Could not update the purchase order, so the stock entry was undone. " & FirstError.Message);
                                Remove(StockTransactions, trx);
                                Set(varPOSaving, false)
                            )
                        ),
                        Set(varRecvError, "Could not create the stock entry. " & FirstError.Message);
                        Set(varPOSaving, false)
                    )
                )
            )
        )
      Text: =If(varPOSaving, "Saving...", "Confirm Receipt")
      Visible: =varShowRecv
      Width: =175
      X: =755
      Y: =494
