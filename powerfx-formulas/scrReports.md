Screens:
  scrReports:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: =Select(btnRpRefresh)
    Children:
      - recRpBg:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =Parent.Width

      - recRpSide:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =230

      - lblRpBrand:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub"
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =20
            Y: =24
            Width: =205
            Height: =36

      - lblRpBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblRpNavSection:
          Control: Label
          Properties:
            Text: ="WORKSPACE"
            Color: =RGBA(148, 163, 184, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =22
            Y: =100
            Width: =190
            Height: =24

      - btnRpNavDashboard:
          Control: Classic/Button
          Properties:
            Text: ="  Dashboard"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =132
            Width: =210
            Height: =42
            OnSelect: =Navigate(scrDashboard, ScreenTransition.None)

      - btnRpNavMaterials:
          Control: Classic/Button
          Properties:
            Text: ="  Materials"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =180
            Width: =210
            Height: =42
            OnSelect: =Navigate(scrMaterials, ScreenTransition.None)

      - btnRpNavSuppliers:
          Control: Classic/Button
          Properties:
            Text: ="  Suppliers"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =228
            Width: =210
            Height: =42
            OnSelect: =Navigate(scrSuppliers, ScreenTransition.None)

      - btnRpNavSites:
          Control: Classic/Button
          Properties:
            Text: ="  Construction Sites"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =276
            Width: =210
            Height: =42
            OnSelect: =Navigate(scrSites, ScreenTransition.None)

      - btnRpNavPO:
          Control: Classic/Button
          Properties:
            Text: ="  Purchase Orders"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =324
            Width: =210
            Height: =42
            OnSelect: =Navigate(scrPurchaseOrders, ScreenTransition.None)

      - btnRpNavRequests:
          Control: Classic/Button
          Properties:
            Text: ="  Material Requests"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =372
            Width: =210
            Height: =42
            OnSelect: =Navigate(scrMaterialRequests, ScreenTransition.None)

      - btnRpNavTransactions:
          Control: Classic/Button
          Properties:
            Text: ="  Stock Transactions"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =420
            Width: =210
            Height: =42
            OnSelect: =Navigate(scrTransactions, ScreenTransition.None)

      - btnRpNavReports:
          Control: Classic/Button
          Properties:
            Text: ="  Reports"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =468
            Width: =210
            Height: =42
            OnSelect: =Select(btnRpRefresh)

      - lblRpSideFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblRpPageTitle:
          Control: Label
          Properties:
            Text: ="Reports"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =400
            Height: =42

      - lblRpPageSub:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Live summary of stock, purchasing and requests  |  " & Text(Today(), "dd mmm yyyy"), "Loading reports...")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =600
            Height: =28

      - lblRpLastRefresh:
          Control: Label
          Properties:
            Text: =If(IsBlank(varLastRefresh), "Not refreshed yet", "Updated " & Text(varLastRefresh, "hh:mm AM/PM"))
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            Align: =Align.Right
            X: =800
            Y: =32
            Width: =250
            Height: =28

      - btnRpRefresh:
          Control: Classic/Button
          Properties:
            Text: =If(varIsLoading, "Loading...", "Refresh Data")
            Fill: =RGBA(23, 43, 77, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            DisabledFill: =RGBA(100, 116, 139, 1)
            Color: =Color.White
            BorderThickness: =0
            DisplayMode: =If(varIsLoading, DisplayMode.Disabled, DisplayMode.Edit)
            X: =1100
            Y: =27
            Width: =230
            Height: =38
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

      - recRpCard1:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =100
            Width: =254
            Height: =72

      - barRpCard1:
          Control: Rectangle
          Properties:
            Fill: =RGBA(37, 99, 235, 1)
            X: =260
            Y: =100
            Width: =6
            Height: =72

      - lblRpCard1Title:
          Control: Label
          Properties:
            Text: ="Inventory Value"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =278
            Y: =106
            Width: =230
            Height: =22

      - lblRpCard1Value:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Rs. " & Text(Sum(Filter(colInventory, IsActive = true), AvailableStock * UnitPrice), "#,##0"), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =278
            Y: =130
            Width: =230
            Height: =38

      - recRpCard2:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =532
            Y: =100
            Width: =254
            Height: =72

      - barRpCard2:
          Control: Rectangle
          Properties:
            Fill: =RGBA(124, 58, 237, 1)
            X: =532
            Y: =100
            Width: =6
            Height: =72

      - lblRpCard2Title:
          Control: Label
          Properties:
            Text: ="Total Purchase Value"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =550
            Y: =106
            Width: =230
            Height: =22

      - lblRpCard2Value:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Rs. " & Text(Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)), "#,##0"), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =550
            Y: =130
            Width: =230
            Height: =38

      - recRpCard3:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =804
            Y: =100
            Width: =254
            Height: =72

      - barRpCard3:
          Control: Rectangle
          Properties:
            Fill: =RGBA(22, 163, 74, 1)
            X: =804
            Y: =100
            Width: =6
            Height: =72

      - lblRpCard3Title:
          Control: Label
          Properties:
            Text: ="Receipt Progress (by value)"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =822
            Y: =106
            Width: =230
            Height: =22

      - lblRpCard3Value:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(Round(100 * Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), Coalesce(ReceivedQuantity, 0) * Coalesce(UnitPrice, 0)) / Max(1, Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0))), 0)) & "%", "-")
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =822
            Y: =130
            Width: =230
            Height: =38

      - recRpCard4:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =1076
            Y: =100
            Width: =254
            Height: =72

      - barRpCard4:
          Control: Rectangle
          Properties:
            Fill: =RGBA(245, 158, 11, 1)
            X: =1076
            Y: =100
            Width: =6
            Height: =72

      - lblRpCard4Title:
          Control: Label
          Properties:
            Text: ="Request Fulfilment Rate"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =1094
            Y: =106
            Width: =230
            Height: =22

      - lblRpCard4Value:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(Round(100 * CountRows(Filter(colRequests, RequestStatus.Value = "Fulfilled")) / Max(1, CountRows(Filter(colRequests, RequestStatus.Value <> "Cancelled" && RequestStatus.Value <> "Rejected"))), 0)) & "%", "-")
            Color: =RGBA(146, 64, 14, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =1094
            Y: =130
            Width: =230
            Height: =38

      - recRpPanel1:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =186
            Width: =525
            Height: =282

      - lblRpTitle1:
          Control: Label
          Properties:
            Text: ="Stock Value by Material (Rs.)"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =14
            X: =276
            Y: =194
            Width: =490
            Height: =28

      - galRpStock:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: |-
              =SortByColumns(
                  AddColumns(Filter(colInventory, IsActive = true), "StockValue", AvailableStock * UnitPrice),
                  "StockValue",
                  SortOrder.Descending
              )
            X: =265
            Y: =228
            Width: =515
            Height: =236
            TemplateSize: =23
            TemplatePadding: =0
            ShowScrollbar: =true
          Children:
            - lblRpStockName:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(23, 43, 77, 1)
                  Size: =9
                  X: =6
                  Y: =2
                  Width: =160
                  Height: =20

            - recRpStockBar:
                Control: Rectangle
                Properties:
                  Fill: =RGBA(37, 99, 235, 1)
                  X: =170
                  Y: =7
                  Width: =240 * Min(1, ThisItem.StockValue / Max(1, Max(Filter(colInventory, IsActive = true), AvailableStock * UnitPrice)))
                  Height: =10

            - lblRpStockValue:
                Control: Label
                Properties:
                  Text: ="Rs. " & Text(ThisItem.StockValue, "#,##0")
                  Color: =RGBA(22, 101, 52, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =9
                  X: =415
                  Y: =2
                  Width: =95
                  Height: =20

      - recRpPanel2:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =805
            Y: =186
            Width: =525
            Height: =282

      - lblRpTitle2:
          Control: Label
          Properties:
            Text: ="Purchase Orders by Status"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =14
            X: =821
            Y: =194
            Width: =490
            Height: =28

      - lblRpHdr2Status:
          Control: Label
          Properties:
            Text: ="STATUS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =8
            X: =816
            Y: =226
            Width: =130
            Height: =18

      - lblRpHdr2Share:
          Control: Label
          Properties:
            Text: ="SHARE OF ORDERS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =8
            X: =956
            Y: =226
            Width: =150
            Height: =18

      - lblRpHdr2Count:
          Control: Label
          Properties:
            Text: ="ORDERS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =1102
            Y: =226
            Width: =60
            Height: =18

      - lblRpHdr2Value:
          Control: Label
          Properties:
            Text: ="VALUE (Rs.)"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =1168
            Y: =226
            Width: =150
            Height: =18

      - galRpPO:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: =["Draft", "Pending", "Approved", "Partially Received", "Received", "Cancelled"]
            X: =810
            Y: =246
            Width: =515
            Height: =216
            TemplateSize: =36
            TemplatePadding: =0
            ShowScrollbar: =false
          Children:
            - lblRpPOStatus:
                Control: Label
                Properties:
                  Text: =ThisItem.Value
                  Color: =Switch(ThisItem.Value, "Draft", RGBA(71, 85, 105, 1), "Pending", RGBA(29, 78, 216, 1), "Approved", RGBA(109, 40, 217, 1), "Partially Received", RGBA(146, 64, 14, 1), "Received", RGBA(22, 101, 52, 1), "Cancelled", RGBA(153, 27, 27, 1), RGBA(71, 85, 105, 1))
                  Fill: =Switch(ThisItem.Value, "Draft", RGBA(226, 232, 240, 1), "Pending", RGBA(219, 234, 254, 1), "Approved", RGBA(237, 233, 254, 1), "Partially Received", RGBA(254, 243, 199, 1), "Received", RGBA(220, 252, 231, 1), "Cancelled", RGBA(254, 226, 226, 1), RGBA(226, 232, 240, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =6
                  Y: =6
                  Width: =130
                  Height: =24

            - recRpPOBar:
                Control: Rectangle
                Properties:
                  Fill: =Switch(ThisItem.Value, "Draft", RGBA(148, 163, 184, 1), "Pending", RGBA(59, 130, 246, 1), "Approved", RGBA(124, 58, 237, 1), "Partially Received", RGBA(245, 158, 11, 1), "Received", RGBA(22, 163, 74, 1), "Cancelled", RGBA(220, 38, 38, 1), RGBA(148, 163, 184, 1))
                  X: =146
                  Y: =13
                  Width: =160 * CountRows(Filter(colPurchaseOrders, OrderStatus.Value = ThisItem.Value)) / Max(1, CountRows(colPurchaseOrders))
                  Height: =10

            - lblRpPOCount:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colPurchaseOrders, OrderStatus.Value = ThisItem.Value)))
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Bold
                  Align: =Align.Right
                  Size: =11
                  X: =292
                  Y: =6
                  Width: =60
                  Height: =24

            - lblRpPOValue:
                Control: Label
                Properties:
                  Text: ="Rs. " & Text(Sum(Filter(colPurchaseOrders, OrderStatus.Value = ThisItem.Value), OrderedQuantity * Coalesce(UnitPrice, 0)), "#,##0")
                  Color: =RGBA(22, 101, 52, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =358
                  Y: =6
                  Width: =150
                  Height: =24

      - recRpPanel3:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =482
            Width: =525
            Height: =268

      - lblRpTitle3:
          Control: Label
          Properties:
            Text: ="Material Requests by Status"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =14
            X: =276
            Y: =490
            Width: =490
            Height: =28

      - lblRpHdr3Status:
          Control: Label
          Properties:
            Text: ="STATUS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =8
            X: =271
            Y: =520
            Width: =130
            Height: =18

      - lblRpHdr3Share:
          Control: Label
          Properties:
            Text: ="SHARE OF REQUESTS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =8
            X: =411
            Y: =520
            Width: =150
            Height: =18

      - lblRpHdr3Count:
          Control: Label
          Properties:
            Text: ="NO."
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =557
            Y: =520
            Width: =60
            Height: =18

      - lblRpHdr3Percent:
          Control: Label
          Properties:
            Text: ="PERCENT"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =623
            Y: =520
            Width: =150
            Height: =18

      - galRpReq:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: =["Pending", "Approved", "Rejected", "Fulfilled", "Cancelled"]
            X: =265
            Y: =540
            Width: =515
            Height: =204
            TemplateSize: =36
            TemplatePadding: =0
            ShowScrollbar: =false
          Children:
            - lblRpReqStatus:
                Control: Label
                Properties:
                  Text: =ThisItem.Value
                  Color: =Switch(ThisItem.Value, "Pending", RGBA(29, 78, 216, 1), "Approved", RGBA(22, 101, 52, 1), "Rejected", RGBA(146, 64, 14, 1), "Fulfilled", RGBA(109, 40, 217, 1), "Cancelled", RGBA(153, 27, 27, 1), RGBA(71, 85, 105, 1))
                  Fill: =Switch(ThisItem.Value, "Pending", RGBA(219, 234, 254, 1), "Approved", RGBA(220, 252, 231, 1), "Rejected", RGBA(254, 243, 199, 1), "Fulfilled", RGBA(237, 233, 254, 1), "Cancelled", RGBA(254, 226, 226, 1), RGBA(226, 232, 240, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =6
                  Y: =6
                  Width: =130
                  Height: =24

            - recRpReqBar:
                Control: Rectangle
                Properties:
                  Fill: =Switch(ThisItem.Value, "Pending", RGBA(59, 130, 246, 1), "Approved", RGBA(22, 163, 74, 1), "Rejected", RGBA(245, 158, 11, 1), "Fulfilled", RGBA(124, 58, 237, 1), "Cancelled", RGBA(220, 38, 38, 1), RGBA(148, 163, 184, 1))
                  X: =146
                  Y: =13
                  Width: =160 * CountRows(Filter(colRequests, RequestStatus.Value = ThisItem.Value)) / Max(1, CountRows(colRequests))
                  Height: =10

            - lblRpReqCount:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colRequests, RequestStatus.Value = ThisItem.Value)))
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Bold
                  Align: =Align.Right
                  Size: =11
                  X: =292
                  Y: =6
                  Width: =60
                  Height: =24

            - lblRpReqPercent:
                Control: Label
                Properties:
                  Text: =Text(Round(100 * CountRows(Filter(colRequests, RequestStatus.Value = ThisItem.Value)) / Max(1, CountRows(colRequests)), 0)) & "%"
                  Color: =RGBA(71, 85, 105, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =358
                  Y: =6
                  Width: =150
                  Height: =24

      - recRpPanel4:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =805
            Y: =482
            Width: =525
            Height: =268

      - lblRpTitle4:
          Control: Label
          Properties:
            Text: ="Activity by Construction Site"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =14
            X: =821
            Y: =490
            Width: =490
            Height: =28

      - lblRpHdr4Site:
          Control: Label
          Properties:
            Text: ="SITE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =8
            X: =816
            Y: =520
            Width: =140
            Height: =18

      - lblRpHdr4Share:
          Control: Label
          Properties:
            Text: ="SHARE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =8
            X: =970
            Y: =520
            Width: =100
            Height: =18

      - lblRpHdr4Value:
          Control: Label
          Properties:
            Text: ="PO VALUE (Rs.)"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =1065
            Y: =520
            Width: =120
            Height: =18

      - lblRpHdr4PO:
          Control: Label
          Properties:
            Text: ="POs"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =1190
            Y: =520
            Width: =40
            Height: =18

      - lblRpHdr4Req:
          Control: Label
          Properties:
            Text: ="REQ"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =1235
            Y: =520
            Width: =40
            Height: =18

      - lblRpHdr4Txn:
          Control: Label
          Properties:
            Text: ="TXN"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =8
            X: =1280
            Y: =520
            Width: =40
            Height: =18

      - galRpSites:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: =SortByColumns(colSites, "Title", SortOrder.Ascending)
            X: =810
            Y: =540
            Width: =515
            Height: =204
            TemplateSize: =40
            TemplatePadding: =0
            ShowScrollbar: =true
          Children:
            - lblRpSiteName:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =10
                  X: =6
                  Y: =3
                  Width: =150
                  Height: =20

            - lblRpSiteSub:
                Control: Label
                Properties:
                  Text: =ThisItem.SiteID & " | " & ThisItem.ProjectStatus.Value
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =8
                  X: =6
                  Y: =21
                  Width: =150
                  Height: =18

            - recRpSiteBar:
                Control: Rectangle
                Properties:
                  Fill: =RGBA(234, 88, 12, 1)
                  X: =160
                  Y: =15
                  Width: =105 * Sum(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID && OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)) / Max(1, Sum(Filter(colPurchaseOrders, OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)))
                  Height: =10

            - lblRpSiteValue:
                Control: Label
                Properties:
                  Text: ="Rs. " & Text(Sum(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID && OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * Coalesce(UnitPrice, 0)), "#,##0")
                  Color: =RGBA(22, 101, 52, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =9
                  X: =255
                  Y: =9
                  Width: =120
                  Height: =22

            - lblRpSitePOs:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID)))
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =380
                  Y: =9
                  Width: =40
                  Height: =22

            - lblRpSiteReq:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colRequests, SiteID = ThisItem.SiteID)))
                  Color: =RGBA(8, 145, 178, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =425
                  Y: =9
                  Width: =40
                  Height: =22

            - lblRpSiteTxn:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colTransactions, SiteID = ThisItem.SiteID)))
                  Color: =RGBA(146, 64, 14, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =470
                  Y: =9
                  Width: =40
                  Height: =22
