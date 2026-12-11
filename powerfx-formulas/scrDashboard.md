Screens:
  scrDashboard:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: |-
        =If(
            !varDataLoaded && !varIsLoading,
            Select(btnRefresh)
        )
    Children:
      - recBackground:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            Height: =Parent.Height
            Width: =Parent.Width

      - recSidebar:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            Height: =Parent.Height
            Width: =230

      - lblBrand:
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

      - lblBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblNavSection:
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

      - btnNavDashboard:
          Control: Classic/Button
          Properties:
            Text: ="  Dashboard"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =132
            Width: =210
            Height: =42
            OnSelect: =Select(btnRefresh)

      - btnNavMaterials:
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
            OnSelect: =Notify("Materials screen will be connected next.", NotificationType.Information)

      - btnNavSuppliers:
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
            OnSelect: =Notify("Supplier screen will be connected next.", NotificationType.Information)

      - btnNavSites:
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
            OnSelect: =Notify("Construction Sites screen will be connected next.", NotificationType.Information)

      - btnNavPO:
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
            OnSelect: =Notify("Purchase Orders screen will be connected next.", NotificationType.Information)

      - btnNavRequests:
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
            OnSelect: =Notify("Material Requests screen will be connected next.", NotificationType.Information)

      - btnNavTransactions:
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
            OnSelect: =Notify("Stock Transactions screen will be connected next.", NotificationType.Information)

      - btnNavReports:
          Control: Classic/Button
          Properties:
            Text: ="  Reports"
            Align: =Align.Left
            Fill: =RGBA(32, 59, 99, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            Color: =Color.White
            BorderThickness: =0
            X: =10
            Y: =468
            Width: =210
            Height: =42
            OnSelect: =Notify("Reports screen will be connected next.", NotificationType.Information)

      - lblSidebarFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblPageTitle:
          Control: Label
          Properties:
            Text: ="Dashboard"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =500
            Height: =42

      - lblPageSub:
          Control: Label
          Properties:
            Text: ="Construction material overview  |  " & Text(Today(), "dd mmm yyyy")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =650
            Height: =28

      - lblLastRefresh:
          Control: Label
          Properties:
            Text: =If(IsBlank(varLastRefresh), "Not refreshed yet", "Updated " & Text(varLastRefresh, "hh:mm AM/PM"))
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            Align: =Align.Right
            X: =850
            Y: =32
            Width: =250
            Height: =28

      - btnRefresh:
          Control: Classic/Button
          Properties:
            Text: =If(varIsLoading, "Loading...", "Refresh Data")
            Fill: =RGBA(23, 43, 77, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            DisabledFill: =RGBA(100, 116, 139, 1)
            Color: =Color.White
            BorderThickness: =0
            DisplayMode: =If(varIsLoading, DisplayMode.Disabled, DisplayMode.Edit)
            X: =1120
            Y: =27
            Width: =150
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

      - tmrAutoRefresh:
          Control: Timer
          Properties:
            Duration: =60000
            AutoStart: =true
            Repeat: =true
            Visible: =true
            X: =1320
            Y: =745
            Width: =1
            Height: =1
            OnTimerEnd: =Select(btnRefresh)

      - recCardMaterials:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =105
            Width: =245
            Height: =105

      - barCardMaterials:
          Control: Rectangle
          Properties:
            Fill: =RGBA(37, 99, 235, 1)
            X: =260
            Y: =105
            Width: =6
            Height: =105

      - lblCardMaterialsTitle:
          Control: Label
          Properties:
            Text: ="Active Materials"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =280
            Y: =118
            Width: =210
            Height: =25

      - lblCardMaterialsValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colMaterials, IsActive = true))), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =29
            X: =280
            Y: =145
            Width: =210
            Height: =48

      - recCardLow:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =535
            Y: =105
            Width: =245
            Height: =105

      - barCardLow:
          Control: Rectangle
          Properties:
            Fill: =RGBA(245, 158, 11, 1)
            X: =535
            Y: =105
            Width: =6
            Height: =105

      - lblCardLowTitle:
          Control: Label
          Properties:
            Text: ="Low Stock Items"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =555
            Y: =118
            Width: =210
            Height: =25

      - lblCardLowValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colInventory, IsActive = true && StockStatus = "Low Stock"))), "-")
            Color: =RGBA(217, 119, 6, 1)
            FontWeight: =FontWeight.Bold
            Size: =29
            X: =555
            Y: =145
            Width: =210
            Height: =48

      - recCardOut:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =810
            Y: =105
            Width: =245
            Height: =105

      - barCardOut:
          Control: Rectangle
          Properties:
            Fill: =RGBA(220, 38, 38, 1)
            X: =810
            Y: =105
            Width: =6
            Height: =105

      - lblCardOutTitle:
          Control: Label
          Properties:
            Text: ="Out of Stock"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =830
            Y: =118
            Width: =210
            Height: =25

      - lblCardOutValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colInventory, IsActive = true && StockStatus = "Out of Stock"))), "-")
            Color: =RGBA(220, 38, 38, 1)
            FontWeight: =FontWeight.Bold
            Size: =29
            X: =830
            Y: =145
            Width: =210
            Height: =48

      - recCardValue:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =1085
            Y: =105
            Width: =245
            Height: =105

      - barCardValue:
          Control: Rectangle
          Properties:
            Fill: =RGBA(22, 163, 74, 1)
            X: =1085
            Y: =105
            Width: =6
            Height: =105

      - lblCardValueTitle:
          Control: Label
          Properties:
            Text: ="Inventory Value"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =1105
            Y: =118
            Width: =210
            Height: =25

      - lblCardValueValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Rs. " & Text(Sum(Filter(colInventory, IsActive = true), AvailableStock * UnitPrice), "#,##0"), "-")
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =1105
            Y: =145
            Width: =220
            Height: =48

      - recCardPO:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =230
            Width: =245
            Height: =105

      - barCardPO:
          Control: Rectangle
          Properties:
            Fill: =RGBA(124, 58, 237, 1)
            X: =260
            Y: =230
            Width: =6
            Height: =105

      - lblCardPOTitle:
          Control: Label
          Properties:
            Text: ="Open Purchase Orders"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =280
            Y: =243
            Width: =215
            Height: =25

      - lblCardPOValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colPurchaseOrders, OrderStatus.Value = "Pending" || OrderStatus.Value = "Approved" || OrderStatus.Value = "Partially Received"))), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =29
            X: =280
            Y: =270
            Width: =210
            Height: =48

      - recCardReq:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =535
            Y: =230
            Width: =245
            Height: =105

      - barCardReq:
          Control: Rectangle
          Properties:
            Fill: =RGBA(8, 145, 178, 1)
            X: =535
            Y: =230
            Width: =6
            Height: =105

      - lblCardReqTitle:
          Control: Label
          Properties:
            Text: ="Pending Requests"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =555
            Y: =243
            Width: =210
            Height: =25

      - lblCardReqValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colRequests, RequestStatus.Value = "Pending"))), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =29
            X: =555
            Y: =270
            Width: =210
            Height: =48

      - recCardSites:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =810
            Y: =230
            Width: =245
            Height: =105

      - barCardSites:
          Control: Rectangle
          Properties:
            Fill: =RGBA(234, 88, 12, 1)
            X: =810
            Y: =230
            Width: =6
            Height: =105

      - lblCardSitesTitle:
          Control: Label
          Properties:
            Text: ="Active Sites"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =830
            Y: =243
            Width: =210
            Height: =25

      - lblCardSitesValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colSites, ProjectStatus.Value = "Active"))), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =29
            X: =830
            Y: =270
            Width: =210
            Height: =48

      - recCardSup:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =1085
            Y: =230
            Width: =245
            Height: =105

      - barCardSup:
          Control: Rectangle
          Properties:
            Fill: =RGBA(79, 70, 229, 1)
            X: =1085
            Y: =230
            Width: =6
            Height: =105

      - lblCardSupTitle:
          Control: Label
          Properties:
            Text: ="Active Suppliers"
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =1105
            Y: =243
            Width: =210
            Height: =25

      - lblCardSupValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colSuppliers, SupplierStatus.Value = "Active"))), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =29
            X: =1105
            Y: =270
            Width: =210
            Height: =48

      - recStockPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =355
            Width: =640
            Height: =365

      - lblStockTitle:
          Control: Label
          Properties:
            Text: ="Current Stock Levels"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =16
            X: =280
            Y: =367
            Width: =400
            Height: =32

      - lblStockSubtitle:
          Control: Label
          Properties:
            Text: ="Available quantities across active materials"
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =280
            Y: =397
            Width: =400
            Height: =22

      - galStockLevels:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: =SortByColumns(Filter(colInventory, IsActive = true), "Title", SortOrder.Ascending)
            X: =275
            Y: =430
            Width: =610
            Height: =275
            TemplateSize: =48
            TemplatePadding: =3
            ShowScrollbar: =true
          Children:
            - lblMaterialName:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =10
                  X: =8
                  Y: =3
                  Width: =230
                  Height: =20

            - lblMaterialCategory:
                Control: Label
                Properties:
                  Text: =ThisItem.Category.Value & " | " & ThisItem.MaterialID
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =8
                  X: =8
                  Y: =23
                  Width: =230
                  Height: =18

            - lblMaterialAvailable:
                Control: Label
                Properties:
                  Text: =Text(ThisItem.AvailableStock, "#,##0") & " " & ThisItem.Unit.Value
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =9
                  X: =240
                  Y: =10
                  Width: =130
                  Height: =24

            - lblMaterialReorder:
                Control: Label
                Properties:
                  Text: ="Reorder at " & Text(ThisItem.ReorderLevel, "#,##0")
                  Color: =RGBA(100, 116, 139, 1)
                  Align: =Align.Right
                  Size: =9
                  X: =375
                  Y: =10
                  Width: =100
                  Height: =24

            - lblMaterialStatus:
                Control: Label
                Properties:
                  Text: =ThisItem.StockStatus
                  Color: =If(ThisItem.StockStatus = "Out of Stock", RGBA(153, 27, 27, 1), If(ThisItem.StockStatus = "Low Stock", RGBA(146, 64, 14, 1), RGBA(22, 101, 52, 1)))
                  Fill: =If(ThisItem.StockStatus = "Out of Stock", RGBA(254, 226, 226, 1), If(ThisItem.StockStatus = "Low Stock", RGBA(254, 243, 199, 1), RGBA(220, 252, 231, 1)))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =8
                  X: =485
                  Y: =10
                  Width: =110
                  Height: =24

      - recAlertPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =920
            Y: =355
            Width: =410
            Height: =365

      - lblAlertTitle:
          Control: Label
          Properties:
            Text: ="Needs Attention"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =16
            X: =940
            Y: =367
            Width: =250
            Height: =32

      - lblAlertSubtitle:
          Control: Label
          Properties:
            Text: ="Inventory items that may need action"
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =940
            Y: =397
            Width: =350
            Height: =22

      - lblAlertCount:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colInventory, IsActive = true && StockStatus <> "In Stock"))) & " alerts", "Loading")
            Color: =RGBA(220, 38, 38, 1)
            Fill: =RGBA(254, 242, 242, 1)
            FontWeight: =FontWeight.Semibold
            Align: =Align.Center
            Size: =10
            X: =1215
            Y: =371
            Width: =90
            Height: =28

      - galAlerts:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: =Filter(colInventory, IsActive = true && StockStatus <> "In Stock")
            X: =935
            Y: =435
            Width: =380
            Height: =265
            TemplateSize: =58
            TemplatePadding: =4
          Children:
            - lblAlertMaterial:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =10
                  X: =8
                  Y: =5
                  Width: =230
                  Height: =22

            - lblAlertDetail:
                Control: Label
                Properties:
                  Text: =Text(ThisItem.AvailableStock, "#,##0") & " available | Reorder level " & Text(ThisItem.ReorderLevel, "#,##0")
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =8
                  X: =8
                  Y: =27
                  Width: =230
                  Height: =20

            - lblAlertStatus:
                Control: Label
                Properties:
                  Text: =ThisItem.StockStatus
                  Color: =If(ThisItem.StockStatus = "Out of Stock", RGBA(153, 27, 27, 1), RGBA(146, 64, 14, 1))
                  Fill: =If(ThisItem.StockStatus = "Out of Stock", RGBA(254, 226, 226, 1), RGBA(254, 243, 199, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =8
                  X: =250
                  Y: =15
                  Width: =115
                  Height: =25

      - lblNoAlerts:
          Control: Label
          Properties:
            Text: ="No stock alerts. All active materials are above their reorder levels."
            Color: =RGBA(22, 101, 52, 1)
            Size: =10
            Visible: =varDataLoaded && IsEmpty(Filter(colInventory, IsActive = true && StockStatus <> "In Stock"))
            X: =950
            Y: =475
            Width: =350
            Height: =70
