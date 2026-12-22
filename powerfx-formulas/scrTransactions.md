Screens:
  scrTransactions:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: |-
        =Set(varShowTrxForm, false);
        Set(varTrxSaving, false);
        Set(varTrxSearchText, "");
        Set(varTrxTypeSel, "All Types");
        Set(varTrxSiteSel, "All Sites");
        ClearCollect(colTxSiteOpts, {Value: "All Sites"});
        ForAll(
            ConstructionSites,
            Collect(colTxSiteOpts, {Value: ThisRecord.Title})
        );
        Select(btnTrxRefresh)
    Children:
      - recTrxBg:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =Parent.Width

      - recTrxSide:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =230

      - lblTrxBrand:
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

      - lblTrxBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblTrxNavSection:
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

      - btnTNavDashboard:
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

      - btnTNavMaterials:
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

      - btnTNavSuppliers:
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

      - btnTNavSites:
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

      - btnTNavPO:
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

      - btnTNavRequests:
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

      - btnTNavTransactions:
          Control: Classic/Button
          Properties:
            Text: ="  Stock Transactions"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =420
            Width: =210
            Height: =42
            OnSelect: =Select(btnTrxRefresh)

      - btnTNavReports:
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

      - lblTrxSideFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblTrxPageTitle:
          Control: Label
          Properties:
            Text: ="Stock Transactions"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =400
            Height: =42

      - lblTrxPageSub:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Showing " & CountRows(galTransactions.AllItems) & " of " & CountRows(colTransactions) & " transactions", "Loading transactions...")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =500
            Height: =28

      - lblTrxLastRefresh:
          Control: Label
          Properties:
            Text: =If(IsBlank(varLastRefresh), "Not refreshed yet", "Updated " & Text(varLastRefresh, "hh:mm AM/PM"))
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            Align: =Align.Right
            X: =700
            Y: =32
            Width: =200
            Height: =28

      - btnTrxRefresh:
          Control: Classic/Button
          Properties:
            Text: =If(varIsLoading, "Loading...", "Refresh Data")
            Fill: =RGBA(23, 43, 77, 1)
            HoverFill: =RGBA(45, 78, 128, 1)
            DisabledFill: =RGBA(100, 116, 139, 1)
            Color: =Color.White
            BorderThickness: =0
            DisplayMode: =If(varIsLoading, DisplayMode.Disabled, DisplayMode.Edit)
            X: =915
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

      - btnAddTrx:
          Control: Classic/Button
          Properties:
            Text: ="+ New Entry"
            Fill: =RGBA(245, 158, 11, 1)
            HoverFill: =RGBA(217, 119, 6, 1)
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            X: =1100
            Y: =27
            Width: =230
            Height: =38
            OnSelect: |-
              =Set(varTrxFormError, "");
              Set(varNewTrxID, "TRX" & Text(Coalesce(Max(colTransactions, Value(Right(TransactionID, 3))), 0) + 1, "000"));
              Reset(ddTrxFormType);
              Reset(ddTrxMaterial);
              Reset(ddTrxFormSite);
              Reset(txtTrxQty);
              Reset(dpTrxDate);
              Reset(txtTrxNote);
              Set(varShowTrxForm, true)

      - recTrxCardTotal:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =100
            Width: =254
            Height: =72

      - barTrxCardTotal:
          Control: Rectangle
          Properties:
            Fill: =RGBA(37, 99, 235, 1)
            X: =260
            Y: =100
            Width: =6
            Height: =72

      - lblTrxCardTotalTitle:
          Control: Label
          Properties:
            Text: ="Total Transactions"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =278
            Y: =106
            Width: =230
            Height: =22

      - lblTrxCardTotalValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(colTransactions)), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =278
            Y: =130
            Width: =230
            Height: =38

      - recTrxCardIn:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =532
            Y: =100
            Width: =254
            Height: =72

      - barTrxCardIn:
          Control: Rectangle
          Properties:
            Fill: =RGBA(22, 163, 74, 1)
            X: =532
            Y: =100
            Width: =6
            Height: =72

      - lblTrxCardInTitle:
          Control: Label
          Properties:
            Text: ="Stock In entries"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =550
            Y: =106
            Width: =230
            Height: =22

      - lblTrxCardInValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colTransactions, TransactionType.Value = "Stock In"))), "-")
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =550
            Y: =130
            Width: =230
            Height: =38

      - recTrxCardOut:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =804
            Y: =100
            Width: =254
            Height: =72

      - barTrxCardOut:
          Control: Rectangle
          Properties:
            Fill: =RGBA(220, 38, 38, 1)
            X: =804
            Y: =100
            Width: =6
            Height: =72

      - lblTrxCardOutTitle:
          Control: Label
          Properties:
            Text: ="Stock Out entries"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =822
            Y: =106
            Width: =230
            Height: =22

      - lblTrxCardOutValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colTransactions, TransactionType.Value = "Stock Out"))), "-")
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =822
            Y: =130
            Width: =230
            Height: =38

      - recTrxCardReturn:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =1076
            Y: =100
            Width: =254
            Height: =72

      - barTrxCardReturn:
          Control: Rectangle
          Properties:
            Fill: =RGBA(245, 158, 11, 1)
            X: =1076
            Y: =100
            Width: =6
            Height: =72

      - lblTrxCardReturnTitle:
          Control: Label
          Properties:
            Text: ="Stock Return entries"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =1094
            Y: =106
            Width: =230
            Height: =22

      - lblTrxCardReturnValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colTransactions, TransactionType.Value = "Stock Return"))), "-")
            Color: =RGBA(146, 64, 14, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =1094
            Y: =130
            Width: =230
            Height: =38

      - txtTrxSearch:
          Control: Classic/TextInput
          Properties:
            HintText: ="Search ID, material, site or description"
            Size: =11
            X: =260
            Y: =186
            Width: =440
            Height: =40
            OnChange: =Set(varTrxSearchText, Self.Text)

      - ddTrxType:
          Control: Classic/DropDown
          Properties:
            Items: =["All Types", "Stock In", "Stock Out", "Stock Return"]
            Size: =11
            X: =715
            Y: =186
            Width: =200
            Height: =40
            OnChange: =Set(varTrxTypeSel, Self.Selected.Value)

      - ddTrxSite:
          Control: Classic/DropDown
          Properties:
            Items: =colTxSiteOpts
            Size: =11
            X: =930
            Y: =186
            Width: =200
            Height: =40
            OnChange: =Set(varTrxSiteSel, Self.Selected.Value)

      - btnTrxReset:
          Control: Classic/Button
          Properties:
            Text: ="Reset Filters"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            X: =1145
            Y: =186
            Width: =185
            Height: =40
            OnSelect: |-
              =Set(varTrxSearchText, "");
              Set(varTrxTypeSel, "All Types");
              Set(varTrxSiteSel, "All Sites");
              Reset(txtTrxSearch);
              Reset(ddTrxType);
              Reset(ddTrxSite)

      - recTrxPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =240
            Width: =1070
            Height: =510

      - recTrxHeader:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =260
            Y: =240
            Width: =1070
            Height: =34

      - lblTrxHdrID:
          Control: Label
          Properties:
            Text: ="TRANSACTION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =273
            Y: =246
            Width: =130
            Height: =22

      - lblTrxHdrMaterial:
          Control: Label
          Properties:
            Text: ="MATERIAL AND SITE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =408
            Y: =246
            Width: =210
            Height: =22

      - lblTrxHdrType:
          Control: Label
          Properties:
            Text: ="TYPE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =628
            Y: =246
            Width: =100
            Height: =22

      - lblTrxHdrQty:
          Control: Label
          Properties:
            Text: ="QUANTITY"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =733
            Y: =246
            Width: =120
            Height: =22

      - lblTrxHdrRef:
          Control: Label
          Properties:
            Text: ="REFERENCE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =868
            Y: =246
            Width: =100
            Height: =22

      - lblTrxHdrDesc:
          Control: Label
          Properties:
            Text: ="DESCRIPTION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =973
            Y: =246
            Width: =340
            Height: =22

      - galTransactions:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: |-
              =With(
                  {
                      siteId: Coalesce(LookUp(colSites, Title = varTrxSiteSel).SiteID, "")
                  },
                  SortByColumns(
                      Filter(
                          colTransactions,
                          Coalesce(varTrxTypeSel, "All Types") = "All Types" || TransactionType.Value = varTrxTypeSel,
                          Coalesce(varTrxSiteSel, "All Sites") = "All Sites" || SiteID = siteId,
                          Len(Coalesce(varTrxSearchText, "")) = 0 ||
                          varTrxSearchText in Title ||
                          varTrxSearchText in TransactionID ||
                          varTrxSearchText in MaterialID ||
                          varTrxSearchText in SiteID
                      ),
                      "TransactionDate",
                      SortOrder.Descending
                  )
              )
            X: =265
            Y: =278
            Width: =1060
            Height: =468
            TemplateSize: =60
            TemplatePadding: =2
            ShowScrollbar: =true
          Children:
            - lblTrxRowID:
                Control: Label
                Properties:
                  Text: =ThisItem.TransactionID
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =11
                  X: =8
                  Y: =8
                  Width: =130
                  Height: =24

            - lblTrxRowDate:
                Control: Label
                Properties:
                  Text: =If(IsBlank(ThisItem.TransactionDate), "-", Text(ThisItem.TransactionDate, "dd mmm yyyy"))
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =8
                  Y: =32
                  Width: =130
                  Height: =20

            - lblTrxRowMaterial:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Title, ThisItem.MaterialID)
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =10
                  X: =143
                  Y: =8
                  Width: =215
                  Height: =24

            - lblTrxRowSite:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colSites, SiteID = ThisItem.SiteID).Title, ThisItem.SiteID)
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =143
                  Y: =32
                  Width: =215
                  Height: =20

            - lblTrxRowType:
                Control: Label
                Properties:
                  Text: =ThisItem.TransactionType.Value
                  Color: =Switch(ThisItem.TransactionType.Value, "Stock In", RGBA(22, 101, 52, 1), "Stock Out", RGBA(153, 27, 27, 1), "Stock Return", RGBA(146, 64, 14, 1), RGBA(71, 85, 105, 1))
                  Fill: =Switch(ThisItem.TransactionType.Value, "Stock In", RGBA(220, 252, 231, 1), "Stock Out", RGBA(254, 226, 226, 1), "Stock Return", RGBA(254, 243, 199, 1), RGBA(226, 232, 240, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =363
                  Y: =17
                  Width: =100
                  Height: =26

            - lblTrxRowQty:
                Control: Label
                Properties:
                  Text: =If(ThisItem.TransactionType.Value = "Stock Out", "- ", "+ ") & If(Mod(Coalesce(ThisItem.Quantity, 0), 1) = 0, Text(Coalesce(ThisItem.Quantity, 0), "#,##0"), Text(Coalesce(ThisItem.Quantity, 0), "#,##0.00"))
                  Color: =If(ThisItem.TransactionType.Value = "Stock Out", RGBA(185, 28, 28, 1), RGBA(22, 101, 52, 1))
                  FontWeight: =FontWeight.Bold
                  Align: =Align.Right
                  Size: =12
                  X: =468
                  Y: =8
                  Width: =120
                  Height: =26

            - lblTrxRowUnit:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Unit.Value, "")
                  Color: =RGBA(100, 116, 139, 1)
                  Align: =Align.Right
                  Size: =9
                  X: =468
                  Y: =32
                  Width: =120
                  Height: =20

            - lblTrxRowRef:
                Control: Label
                Properties:
                  Text: =If(IsBlank(Find(" | ", ThisItem.Title)), "-", Left(ThisItem.Title, Find(" | ", ThisItem.Title) - 1))
                  Color: =RGBA(37, 99, 235, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =10
                  X: =603
                  Y: =17
                  Width: =100
                  Height: =26

            - lblTrxRowDesc:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(71, 85, 105, 1)
                  Size: =9
                  X: =708
                  Y: =8
                  Width: =340
                  Height: =44

      - lblTrxEmpty:
          Control: Label
          Properties:
            Text: ="No transactions match your search or filters."
            Color: =RGBA(100, 116, 139, 1)
            Align: =Align.Center
            Size: =12
            Visible: =varDataLoaded && CountRows(galTransactions.AllItems) = 0
            X: =260
            Y: =380
            Width: =1070
            Height: =40

      - recTrxFormDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowTrxForm

      - recTrxFormPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =380
            Y: =40
            Width: =620
            Height: =670
            Visible: =varShowTrxForm

      - lblTrxFormTitle:
          Control: Label
          Properties:
            Text: ="New Stock Entry"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =400
            Y: =52
            Width: =560
            Height: =40
            Visible: =varShowTrxForm

      - lblTrxFormIDCap:
          Control: Label
          Properties:
            Text: ="Transaction ID"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =100
            Width: =270
            Height: =22
            Visible: =varShowTrxForm

      - lblTrxFormID:
          Control: Label
          Properties:
            Text: =varNewTrxID
            Color: =RGBA(23, 43, 77, 1)
            Fill: =RGBA(241, 245, 249, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =400
            Y: =124
            Width: =270
            Height: =38
            Visible: =varShowTrxForm

      - lblTrxFormTypeCap:
          Control: Label
          Properties:
            Text: ="Entry Type"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =100
            Width: =260
            Height: =22
            Visible: =varShowTrxForm

      - ddTrxFormType:
          Control: Classic/DropDown
          Properties:
            Items: =["Stock Return", "Stock Out"]
            Size: =12
            X: =700
            Y: =124
            Width: =260
            Height: =38
            Visible: =varShowTrxForm

      - lblTrxFormMaterialCap:
          Control: Label
          Properties:
            Text: ="Material"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =176
            Width: =560
            Height: =22
            Visible: =varShowTrxForm

      - ddTrxMaterial:
          Control: Classic/DropDown
          Properties:
            Items: |-
              =ForAll(
                  Filter(colMaterials, IsActive = true),
                  {Value: Title & " (" & MaterialID & ")", Id: MaterialID, Name: Title}
              )
            Size: =12
            X: =400
            Y: =200
            Width: =560
            Height: =40
            Visible: =varShowTrxForm

      - lblTrxFormSiteCap:
          Control: Label
          Properties:
            Text: ="Construction Site"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =252
            Width: =560
            Height: =22
            Visible: =varShowTrxForm

      - ddTrxFormSite:
          Control: Classic/DropDown
          Properties:
            Items: |-
              =ForAll(
                  colSites,
                  {Value: Title & " (" & SiteID & ")", Id: SiteID, Name: Title}
              )
            Size: =12
            X: =400
            Y: =276
            Width: =560
            Height: =40
            Visible: =varShowTrxForm

      - lblTrxFormQtyCap:
          Control: Label
          Properties:
            Text: ="Quantity (" & Coalesce(LookUp(colMaterials, MaterialID = ddTrxMaterial.Selected.Id).Unit.Value, "units") & ")"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =328
            Width: =270
            Height: =22
            Visible: =varShowTrxForm

      - txtTrxQty:
          Control: Classic/TextInput
          Properties:
            Default: ="1"
            Format: =TextFormat.Number
            Size: =12
            X: =400
            Y: =352
            Width: =270
            Height: =40
            Visible: =varShowTrxForm

      - lblTrxFormDateCap:
          Control: Label
          Properties:
            Text: ="Transaction Date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =328
            Width: =260
            Height: =22
            Visible: =varShowTrxForm

      - dpTrxDate:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =Today()
            Size: =12
            X: =700
            Y: =352
            Width: =260
            Height: =40
            Visible: =varShowTrxForm

      - lblTrxFormNoteCap:
          Control: Label
          Properties:
            Text: ="Reason or note (optional)"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =404
            Width: =560
            Height: =22
            Visible: =varShowTrxForm

      - txtTrxNote:
          Control: Classic/TextInput
          Properties:
            Default: =""
            HintText: ="For example unused material returned, or damaged in storage"
            Size: =12
            X: =400
            Y: =428
            Width: =560
            Height: =40
            Visible: =varShowTrxForm

      - lblTrxFormInfo:
          Control: Label
          Properties:
            Text: =If(IsBlank(ddTrxMaterial.Selected.Id) || IsBlank(ddTrxFormSite.Selected.Id), "", If(ddTrxFormType.Selected.Value = "Stock Out", "In stock now - " & Text(Coalesce(LookUp(colInventory, MaterialID = ddTrxMaterial.Selected.Id).AvailableStock, 0)) & " " & Coalesce(LookUp(colMaterials, MaterialID = ddTrxMaterial.Selected.Id).Unit.Value, ""), "Can be returned from this site - " & Text(Sum(Filter(colTransactions, MaterialID = ddTrxMaterial.Selected.Id && SiteID = ddTrxFormSite.Selected.Id && TransactionType.Value = "Stock Out"), Quantity) - Sum(Filter(colTransactions, MaterialID = ddTrxMaterial.Selected.Id && SiteID = ddTrxFormSite.Selected.Id && TransactionType.Value = "Stock Return"), Quantity)) & " " & Coalesce(LookUp(colMaterials, MaterialID = ddTrxMaterial.Selected.Id).Unit.Value, "")))
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Semibold
            Size: =11
            X: =400
            Y: =484
            Width: =560
            Height: =30
            Visible: =varShowTrxForm

      - lblTrxFormNote:
          Control: Label
          Properties:
            Text: ="Stock In is recorded only by receiving a purchase order, and issuing to a request is done from Material Requests. A Stock Out here is for material that leaves stock without a request, and it can never take stock below zero. Entries cannot be edited or deleted."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =400
            Y: =520
            Width: =560
            Height: =52
            Visible: =varShowTrxForm

      - lblTrxFormError:
          Control: Label
          Properties:
            Text: =varTrxFormError
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =400
            Y: =580
            Width: =560
            Height: =44
            Visible: =varShowTrxForm && !IsBlank(varTrxFormError)

      - btnTrxFormClose:
          Control: Classic/Button
          Properties:
            Text: ="Close"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            DisplayMode: =If(varTrxSaving, DisplayMode.Disabled, DisplayMode.Edit)
            X: =640
            Y: =640
            Width: =150
            Height: =42
            Visible: =varShowTrxForm
            OnSelect: =Set(varShowTrxForm, false)

      - btnTrxFormSave:
          Control: Classic/Button
          Properties:
            Text: =If(varTrxSaving, "Saving...", "Save Entry")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            DisabledFill: =RGBA(148, 163, 184, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            DisplayMode: =If(varTrxSaving, DisplayMode.Disabled, DisplayMode.Edit)
            X: =805
            Y: =640
            Width: =175
            Height: =42
            Visible: =varShowTrxForm
            OnSelect: |-
              =If(
                  varTrxSaving,
                  false,
                  IsBlank(ddTrxMaterial.Selected.Id),
                  Set(varTrxFormError, "Please select a material."),
                  IsBlank(ddTrxFormSite.Selected.Id),
                  Set(varTrxFormError, "Please select a construction site."),
                  !IsNumeric(txtTrxQty.Text) || Value(txtTrxQty.Text) <= 0,
                  Set(varTrxFormError, "Quantity must be a number greater than 0."),
                  Set(varTrxFormError, "");
                  Set(varTrxSaving, true);
                  Refresh(StockTransactions);
                  Refresh(Materials);
                  ClearCollect(colTransactions, StockTransactions);
                  ClearCollect(colMaterials, Materials);
                  With(
                      {
                          mid: ddTrxMaterial.Selected.Id,
                          sid: ddTrxFormSite.Selected.Id,
                          q: Value(txtTrxQty.Text),
                          typ: ddTrxFormType.Selected.Value,
                          newID: "TRX" & Text(Coalesce(Max(colTransactions, Value(Right(TransactionID, 3))), 0) + 1, "000")
                      },
                      With(
                          {
                              avail:
                                  Coalesce(LookUp(colMaterials, MaterialID = mid).OpeningStock, 0) +
                                  Sum(Filter(colTransactions, MaterialID = mid && TransactionType.Value = "Stock In"), Quantity) +
                                  Sum(Filter(colTransactions, MaterialID = mid && TransactionType.Value = "Stock Return"), Quantity) -
                                  Sum(Filter(colTransactions, MaterialID = mid && TransactionType.Value = "Stock Out"), Quantity),
                              returnable:
                                  Sum(Filter(colTransactions, MaterialID = mid && SiteID = sid && TransactionType.Value = "Stock Out"), Quantity) -
                                  Sum(Filter(colTransactions, MaterialID = mid && SiteID = sid && TransactionType.Value = "Stock Return"), Quantity)
                          },
                          If(
                              typ = "Stock Out" && q > avail,
                              Set(varTrxFormError, "Not enough stock. Available is " & Text(avail) & " but " & Text(q) & " was entered. Nothing was saved.");
                              Set(varTrxSaving, false),
                              typ = "Stock Return" && q > returnable,
                              Set(varTrxFormError, "This site can only return " & Text(returnable) & " of this material, which is what it received and has not already returned. Nothing was saved.");
                              Set(varTrxSaving, false),
                              IfError(
                                  Patch(
                                      StockTransactions,
                                      Defaults(StockTransactions),
                                      {
                                          Title: If(typ = "Stock Return", "Returned ", "Issued ") & ddTrxMaterial.Selected.Name & " - " & ddTrxFormSite.Selected.Name & If(IsBlank(Trim(txtTrxNote.Text)), "", " (" & Trim(txtTrxNote.Text) & ")"),
                                          TransactionID: newID,
                                          MaterialID: mid,
                                          SiteID: sid,
                                          TransactionType: {Value: typ},
                                          Quantity: q,
                                          TransactionDate: dpTrxDate.SelectedDate
                                      }
                                  );
                                  Set(varShowTrxForm, false);
                                  Set(varTrxSaving, false);
                                  Select(btnTrxRefresh);
                                  Notify(newID & " saved. " & typ & " of " & Text(q) & " recorded.", NotificationType.Success),
                                  Set(varTrxFormError, "Could not save the entry. " & FirstError.Message);
                                  Set(varTrxSaving, false)
                              )
                          )
                      )
                  )
              )
