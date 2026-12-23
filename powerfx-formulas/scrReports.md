- recRpBg:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      Height: =Parent.Height
      Width: =Parent.Width
- recRpSide:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(23, 43, 77, 1)
      Height: =Parent.Height
      Width: =230
- lblRpBrand:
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
- lblRpBrandSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(180, 195, 215, 1)
      Height: =25
      Size: =9
      Text: ="CONSTRUCTION MANAGEMENT"
      Width: =205
      X: =20
      Y: =62
- lblRpNavSection:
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
- btnRpNavDashboard:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrDashboard, ScreenTransition.None)
      Text: ="  Dashboard"
      Width: =210
      X: =10
      Y: =132
- btnRpNavMaterials:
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
- btnRpNavSuppliers:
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
- btnRpNavSites:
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
- btnRpNavPO:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrPurchaseOrders, ScreenTransition.None)
      Text: ="  Purchase Orders"
      Width: =210
      X: =10
      Y: =324
- btnRpNavRequests:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrMaterialRequests, ScreenTransition.None)
      Text: ="  Material Requests"
      Width: =210
      X: =10
      Y: =372
- btnRpNavTransactions:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Navigate(scrTransactions, ScreenTransition.None)
      Text: ="  Stock Transactions"
      Width: =210
      X: =10
      Y: =420
- btnRpNavReports:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(59, 130, 246, 1)
      Height: =42
      HoverFill: =RGBA(59, 130, 246, 1)
      OnSelect: =Select(btnRpRefresh)
      Text: ="  Reports"
      Width: =210
      X: =10
      Y: =468
- lblRpSideFooter:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(148, 163, 184, 1)
      Height: =30
      Size: =8
      Text: ="SiteSupplyHub | Inventory Workspace"
      Width: =205
      X: =15
      Y: =Parent.Height - 45
- lblRpPageTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =42
      Size: =26
      Text: ="Reports"
      Width: =400
      X: =260
      Y: =18
- lblRpPageSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =28
      Size: =11
      Text: =If(varDataLoaded, "Live summary of stock, purchasing and requests  |  " & Text(Today(), "dd mmm yyyy"), "Loading reports...")
      Width: =600
      X: =262
      Y: =60
- lblRpLastRefresh:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      Height: =28
      Size: =10
      Text: =If(IsBlank(varLastRefresh), "Not refreshed yet", "Updated " & Text(varLastRefresh, "hh:mm AM/PM"))
      Width: =250
      X: =800
      Y: =32
- btnRpRefresh:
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
      Width: =230
      X: =1100
      Y: =27
- recRpCard1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =260
      Y: =100
- barRpCard1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(37, 99, 235, 1)
      Height: =72
      Width: =6
      X: =260
      Y: =100
- lblRpCard1Title:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Inventory Value"
      Width: =230
      X: =278
      Y: =106
- lblRpCard1Value:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =20
      Text: =If(varDataLoaded, "Rs. " & Text(Sum(Filter(colInventory, IsActive = true), AvailableStock * UnitPrice), "#,##0"), "-")
      Width: =230
      X: =278
      Y: =130
- recRpCard2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =532
      Y: =100
- barRpCard2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(124, 58, 237, 1)
      Height: =72
      Width: =6
      X: =532
      Y: =100
- lblRpCard2Title:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Total Purchase Value"
      Width: =230
      X: =550
      Y: =106
- lblRpCard2Value:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =20
      Text: =If(varDataLoaded, "Rs. " & Text(Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)), "#,##0"), "-")
      Width: =230
      X: =550
      Y: =130
- recRpCard3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =804
      Y: =100
- barRpCard3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(22, 163, 74, 1)
      Height: =72
      Width: =6
      X: =804
      Y: =100
- lblRpCard3Title:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Receipt Progress (by value)"
      Width: =230
      X: =822
      Y: =106
- lblRpCard3Value:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(22, 101, 52, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =22
      Text: =If(varDataLoaded, Text(Round(100 * Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), Coalesce(ReceivedQuantity, 0) * Coalesce(UnitPrice, 0)) / Max(1, Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0))), 0)) & "%", "-")
      Width: =230
      X: =822
      Y: =130
- recRpCard4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =72
      Width: =254
      X: =1076
      Y: =100
- barRpCard4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(245, 158, 11, 1)
      Height: =72
      Width: =6
      X: =1076
      Y: =100
- lblRpCard4Title:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Request Fulfilment Rate"
      Width: =230
      X: =1094
      Y: =106
- lblRpCard4Value:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(146, 64, 14, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      Size: =22
      Text: =If(varDataLoaded, Text(Round(100 * CountRows(Filter(colRequests, RequestStatus.Value = "Fulfilled")) / Max(1, CountRows(Filter(colRequests, RequestStatus.Value <> "Cancelled" && RequestStatus.Value <> "Rejected"))), 0)) & "%", "-")
      Width: =230
      X: =1094
      Y: =130
- recRpPanel1:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =282
      Width: =525
      X: =260
      Y: =186
- lblRpTitle1:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Semibold
      Height: =28
      Size: =14
      Text: ="Stock Value by Material (Rs.)"
      Width: =490
      X: =276
      Y: =194
- galRpStock:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =236
      Items: =Sort(Filter(colInventory, IsActive = true), AvailableStock * UnitPrice, SortOrder.Descending)
      TemplateSize: =23
      Width: =515
      X: =265
      Y: =228
    Children:
      - lblRpStockName:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            Height: =20
            Size: =9
            Text: =ThisItem.Title
            Width: =160
            X: =6
            Y: =2
      - recRpStockBar:
          Control: Rectangle@2.3.0
          Properties:
            Fill: =RGBA(37, 99, 235, 1)
            Height: =10
            Width: =240 * Min(1, (ThisItem.AvailableStock * ThisItem.UnitPrice) / Max(1, Max(colInventory, AvailableStock * UnitPrice)))
            X: =170
            Y: =7
      - lblRpStockValue:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Semibold
            Height: =20
            Size: =9
            Text: ="Rs. " & Text(ThisItem.AvailableStock * ThisItem.UnitPrice, "#,##0")
            Width: =95
            X: =415
            Y: =2
- recRpPanel2:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =282
      Width: =525
      X: =805
      Y: =186
- lblRpTitle2:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Semibold
      Height: =28
      Size: =14
      Text: ="Purchase Orders by Status"
      Width: =490
      X: =821
      Y: =194
- lblRpHdr2Status:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="STATUS"
      Width: =130
      X: =816
      Y: =226
- lblRpHdr2Share:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="SHARE OF ORDERS"
      X: =956
      Y: =226
- lblRpHdr2Count:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="ORDERS"
      Width: =60
      X: =1102
      Y: =226
- lblRpHdr2Value:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="VALUE (Rs.)"
      X: =1168
      Y: =226
- galRpPO:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =216
      Items: =["Draft", "Pending", "Approved", "Partially Received", "Received", "Cancelled"]
      ShowScrollbar: =false
      TemplateSize: =36
      Width: =515
      X: =810
      Y: =246
    Children:
      - lblRpPOStatus:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Center
            Color: =Switch(ThisItem.Value, "Draft", RGBA(71, 85, 105, 1), "Pending", RGBA(29, 78, 216, 1), "Approved", RGBA(109, 40, 217, 1), "Partially Received", RGBA(146, 64, 14, 1), "Received", RGBA(22, 101, 52, 1), "Cancelled", RGBA(153, 27, 27, 1), RGBA(71, 85, 105, 1))
            Fill: =Switch(ThisItem.Value, "Draft", RGBA(226, 232, 240, 1), "Pending", RGBA(219, 234, 254, 1), "Approved", RGBA(237, 233, 254, 1), "Partially Received", RGBA(254, 243, 199, 1), "Received", RGBA(220, 252, 231, 1), "Cancelled", RGBA(254, 226, 226, 1), RGBA(226, 232, 240, 1))
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =9
            Text: =ThisItem.Value
            Width: =130
            X: =6
            Y: =6
      - recRpPOBar:
          Control: Rectangle@2.3.0
          Properties:
            Fill: =Switch(ThisItem.Value, "Draft", RGBA(148, 163, 184, 1), "Pending", RGBA(59, 130, 246, 1), "Approved", RGBA(124, 58, 237, 1), "Partially Received", RGBA(245, 158, 11, 1), "Received", RGBA(22, 163, 74, 1), "Cancelled", RGBA(220, 38, 38, 1), RGBA(148, 163, 184, 1))
            Height: =10
            Width: =160 * CountRows(Filter(colPurchaseOrders, OrderStatus.Value = ThisItem.Value)) / Max(1, CountRows(colPurchaseOrders))
            X: =146
            Y: =13
      - lblRpPOCount:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Height: =24
            Size: =11
            Text: =Text(CountRows(Filter(colPurchaseOrders, OrderStatus.Value = ThisItem.Value)))
            Width: =60
            X: =292
            Y: =6
      - lblRpPOValue:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =10
            Text: ="Rs. " & Text(Sum(Filter(colPurchaseOrders, OrderStatus.Value = ThisItem.Value), OrderedQuantity * Coalesce(UnitPrice, 0)), "#,##0")
            X: =358
            Y: =6
- recRpPanel3:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =268
      Width: =525
      X: =260
      Y: =482
- lblRpTitle3:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Semibold
      Height: =28
      Size: =14
      Text: ="Material Requests by Status"
      Width: =490
      X: =276
      Y: =490
- lblRpHdr3Status:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="STATUS"
      Width: =130
      X: =271
      Y: =520
- lblRpHdr3Share:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="SHARE OF REQUESTS"
      X: =411
      Y: =520
- lblRpHdr3Count:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="NO."
      Width: =60
      X: =557
      Y: =520
- lblRpHdr3Percent:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="PERCENT"
      X: =623
      Y: =520
- galRpReq:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =204
      Items: =["Pending", "Approved", "Rejected", "Fulfilled", "Cancelled"]
      ShowScrollbar: =false
      TemplateSize: =36
      Width: =515
      X: =265
      Y: =540
    Children:
      - lblRpReqStatus:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Center
            Color: =Switch(ThisItem.Value, "Pending", RGBA(29, 78, 216, 1), "Approved", RGBA(22, 101, 52, 1), "Rejected", RGBA(146, 64, 14, 1), "Fulfilled", RGBA(109, 40, 217, 1), "Cancelled", RGBA(153, 27, 27, 1), RGBA(71, 85, 105, 1))
            Fill: =Switch(ThisItem.Value, "Pending", RGBA(219, 234, 254, 1), "Approved", RGBA(220, 252, 231, 1), "Rejected", RGBA(254, 243, 199, 1), "Fulfilled", RGBA(237, 233, 254, 1), "Cancelled", RGBA(254, 226, 226, 1), RGBA(226, 232, 240, 1))
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =9
            Text: =ThisItem.Value
            Width: =130
            X: =6
            Y: =6
      - recRpReqBar:
          Control: Rectangle@2.3.0
          Properties:
            Fill: =Switch(ThisItem.Value, "Pending", RGBA(59, 130, 246, 1), "Approved", RGBA(22, 163, 74, 1), "Rejected", RGBA(245, 158, 11, 1), "Fulfilled", RGBA(124, 58, 237, 1), "Cancelled", RGBA(220, 38, 38, 1), RGBA(148, 163, 184, 1))
            Height: =10
            Width: =160 * CountRows(Filter(colRequests, RequestStatus.Value = ThisItem.Value)) / Max(1, CountRows(colRequests))
            X: =146
            Y: =13
      - lblRpReqCount:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Height: =24
            Size: =11
            Text: =Text(CountRows(Filter(colRequests, RequestStatus.Value = ThisItem.Value)))
            Width: =60
            X: =292
            Y: =6
      - lblRpReqPercent:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(71, 85, 105, 1)
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =10
            Text: =Text(Round(100 * CountRows(Filter(colRequests, RequestStatus.Value = ThisItem.Value)) / Max(1, CountRows(colRequests)), 0)) & "%"
            X: =358
            Y: =6
- recRpPanel4:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =268
      Width: =525
      X: =805
      Y: =482
- lblRpTitle4:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Semibold
      Height: =28
      Size: =14
      Text: ="Activity by Construction Site"
      Width: =490
      X: =821
      Y: =490
- lblRpHdr4Site:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="SITE"
      Width: =140
      X: =816
      Y: =520
- lblRpHdr4Share:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="SHARE"
      Width: =100
      X: =970
      Y: =520
- lblRpHdr4Value:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="PO VALUE (Rs.)"
      Width: =120
      X: =1065
      Y: =520
- lblRpHdr4PO:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="POs"
      Width: =40
      X: =1190
      Y: =520
- lblRpHdr4Req:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="REQ"
      Width: =40
      X: =1235
      Y: =520
- lblRpHdr4Txn:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =18
      Size: =8
      Text: ="TXN"
      Width: =40
      X: =1280
      Y: =520
- galRpSites:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =204
      Items: =SortByColumns(colSites, "Title", SortOrder.Ascending)
      TemplateSize: =40
      Width: =515
      X: =810
      Y: =540
    Children:
      - lblRpSiteName:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =20
            Size: =9
            Text: =If(Len(ThisItem.Title) > 22, Left(ThisItem.Title, 21) & "...", ThisItem.Title)
            X: =6
            Y: =3
      - lblRpSiteSub:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =18
            Size: =8
            Text: =ThisItem.SiteID & " | " & ThisItem.ProjectStatus.Value
            X: =6
            Y: =21
      - recRpSiteBar:
          Control: Rectangle@2.3.0
          Properties:
            Fill: =RGBA(234, 88, 12, 1)
            Height: =10
            Width: =105 * Sum(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID && OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)) / Max(1, Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)))
            X: =160
            Y: =15
      - lblRpSiteValue:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Semibold
            Height: =22
            Size: =9
            Text: ="Rs. " & Text(Coalesce(Sum(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID && OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)), 0), "#,##0")
            Width: =120
            X: =255
            Y: =9
      - lblRpSitePOs:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =22
            Size: =10
            Text: =Text(CountRows(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID)))
            Width: =40
            X: =380
            Y: =9
      - lblRpSiteReq:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(8, 145, 178, 1)
            FontWeight: =FontWeight.Semibold
            Height: =22
            Size: =10
            Text: =Text(CountRows(Filter(colRequests, SiteID = ThisItem.SiteID)))
            Width: =40
            X: =425
            Y: =9
      - lblRpSiteTxn:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(146, 64, 14, 1)
            FontWeight: =FontWeight.Semibold
            Height: =22
            Size: =10
            Text: =Text(CountRows(Filter(colTransactions, SiteID = ThisItem.SiteID)))
            Width: =40
            X: =470
            Y: =9
