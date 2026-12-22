Screens:
  scrMaterialRequests:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: |-
        =Set(varShowReqForm, false);
        Set(varShowFulfill, false);
        Set(varReqSaving, false);
        Set(varReqSearchText, "");
        Set(varReqStatusSel, "All Status");
        ClearCollect(colReqStatusOpts, {Value: "All Status"});
        ForAll(
            Choices(MaterialRequests.RequestStatus),
            Collect(colReqStatusOpts, {Value: ThisRecord.Value})
        );
        Select(btnReqRefresh)
    Children:
      - recReqBg:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =Parent.Width

      - recReqSide:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =230

      - lblReqBrand:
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

      - lblReqBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblReqNavSection:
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

      - btnRNavDashboard:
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

      - btnRNavMaterials:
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

      - btnRNavSuppliers:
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

      - btnRNavSites:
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

      - btnRNavPO:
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

      - btnRNavRequests:
          Control: Classic/Button
          Properties:
            Text: ="  Material Requests"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =372
            Width: =210
            Height: =42
            OnSelect: =Select(btnReqRefresh)

      - btnRNavTransactions:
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

      - btnRNavReports:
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

      - lblReqSideFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblReqPageTitle:
          Control: Label
          Properties:
            Text: ="Material Requests"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =400
            Height: =42

      - lblReqPageSub:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Showing " & CountRows(galRequests.AllItems) & " of " & CountRows(colRequests) & " requests", "Loading material requests...")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =500
            Height: =28

      - lblReqLastRefresh:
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

      - btnReqRefresh:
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

      - btnAddRequest:
          Control: Classic/Button
          Properties:
            Text: ="+ New Request"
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
              =Set(varReqEditMode, false);
              Set(varReqFormError, "");
              Set(varReqCancelArm, false);
              Set(varNewReqID, "REQ" & Text(Coalesce(Max(colRequests, Value(Right(RequestID, 3))), 0) + 1, "000"));
              Reset(ddReqFormStatus);
              Reset(ddReqMaterial);
              Reset(ddReqSite);
              Reset(txtReqQty);
              Reset(txtReqBy);
              Reset(dpReqDate);
              Reset(dpReqRequired);
              Set(varShowReqForm, true)

      - recReqCardTotal:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =100
            Width: =254
            Height: =72

      - barReqCardTotal:
          Control: Rectangle
          Properties:
            Fill: =RGBA(37, 99, 235, 1)
            X: =260
            Y: =100
            Width: =6
            Height: =72

      - lblReqCardTotalTitle:
          Control: Label
          Properties:
            Text: ="Total Requests"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =278
            Y: =106
            Width: =230
            Height: =22

      - lblReqCardTotalValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(colRequests)), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =278
            Y: =130
            Width: =230
            Height: =38

      - recReqCardPending:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =532
            Y: =100
            Width: =254
            Height: =72

      - barReqCardPending:
          Control: Rectangle
          Properties:
            Fill: =RGBA(8, 145, 178, 1)
            X: =532
            Y: =100
            Width: =6
            Height: =72

      - lblReqCardPendingTitle:
          Control: Label
          Properties:
            Text: ="Awaiting Approval"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =550
            Y: =106
            Width: =230
            Height: =22

      - lblReqCardPendingValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colRequests, RequestStatus.Value = "Pending"))), "-")
            Color: =RGBA(8, 145, 178, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =550
            Y: =130
            Width: =230
            Height: =38

      - recReqCardApproved:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =804
            Y: =100
            Width: =254
            Height: =72

      - barReqCardApproved:
          Control: Rectangle
          Properties:
            Fill: =RGBA(22, 163, 74, 1)
            X: =804
            Y: =100
            Width: =6
            Height: =72

      - lblReqCardApprovedTitle:
          Control: Label
          Properties:
            Text: ="Approved, Ready to Issue"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =822
            Y: =106
            Width: =230
            Height: =22

      - lblReqCardApprovedValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colRequests, RequestStatus.Value = "Approved"))), "-")
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =822
            Y: =130
            Width: =230
            Height: =38

      - recReqCardOverdue:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =1076
            Y: =100
            Width: =254
            Height: =72

      - barReqCardOverdue:
          Control: Rectangle
          Properties:
            Fill: =RGBA(220, 38, 38, 1)
            X: =1076
            Y: =100
            Width: =6
            Height: =72

      - lblReqCardOverdueTitle:
          Control: Label
          Properties:
            Text: ="Overdue Open Requests"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =1094
            Y: =106
            Width: =230
            Height: =22

      - lblReqCardOverdueValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colRequests, (RequestStatus.Value = "Pending" || RequestStatus.Value = "Approved") && !IsBlank(RequiredDate) && RequiredDate < Today()))), "-")
            Color: =RGBA(220, 38, 38, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =1094
            Y: =130
            Width: =230
            Height: =38

      - txtReqSearch:
          Control: Classic/TextInput
          Properties:
            HintText: ="Search request ID, material, site or requested by"
            Size: =11
            X: =260
            Y: =186
            Width: =460
            Height: =40
            OnChange: =Set(varReqSearchText, txtReqSearch.Text)

      - ddReqStatus:
          Control: Classic/DropDown
          Properties:
            Items: =colReqStatusOpts
            Size: =11
            X: =735
            Y: =186
            Width: =230
            Height: =40
            OnChange: =Set(varReqStatusSel, ddReqStatus.Selected.Value)

      - btnReqReset:
          Control: Classic/Button
          Properties:
            Text: ="Reset Filters"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            X: =980
            Y: =186
            Width: =150
            Height: =40
            OnSelect: |-
              =Set(varReqSearchText, "");
              Set(varReqStatusSel, "All Status");
              Reset(txtReqSearch);
              Reset(ddReqStatus)

      - recReqPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =240
            Width: =1070
            Height: =510

      - recReqHeader:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =260
            Y: =240
            Width: =1070
            Height: =34

      - lblReqHdrReq:
          Control: Label
          Properties:
            Text: ="REQUEST"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =273
            Y: =246
            Width: =130
            Height: =22

      - lblReqHdrMaterial:
          Control: Label
          Properties:
            Text: ="MATERIAL AND SITE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =408
            Y: =246
            Width: =205
            Height: =22

      - lblReqHdrBy:
          Control: Label
          Properties:
            Text: ="REQUESTED BY"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =618
            Y: =246
            Width: =110
            Height: =22

      - lblReqHdrQty:
          Control: Label
          Properties:
            Text: ="QUANTITY"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =733
            Y: =246
            Width: =95
            Height: =22

      - lblReqHdrStock:
          Control: Label
          Properties:
            Text: ="IN STOCK"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =833
            Y: =246
            Width: =85
            Height: =22

      - lblReqHdrRequired:
          Control: Label
          Properties:
            Text: ="REQUIRED BY"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =923
            Y: =246
            Width: =95
            Height: =22

      - lblReqHdrStatus:
          Control: Label
          Properties:
            Text: ="STATUS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1023
            Y: =246
            Width: =100
            Height: =22

      - lblReqHdrAction:
          Control: Label
          Properties:
            Text: ="ACTION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1131
            Y: =246
            Width: =185
            Height: =22

      - galRequests:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: |-
              =With(
                  {
                      fText: Lower(Trim(Coalesce(varReqSearchText, "")))
                  },
                  SortByColumns(
                      Filter(
                          colRequests,
                          Len(fText) = 0 ||
                          fText in Lower(RequestID) ||
                          fText in Lower(Title) ||
                          fText in Lower(MaterialID) ||
                          fText in Lower(SiteID) ||
                          fText in Lower(RequestedBy),
                          Coalesce(varReqStatusSel, "All Status") = "All Status" ||
                          RequestStatus.Value = varReqStatusSel
                      ),
                      "RequestID",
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
            - lblReqRowID:
                Control: Label
                Properties:
                  Text: =ThisItem.RequestID
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =11
                  X: =8
                  Y: =8
                  Width: =130
                  Height: =24

            - lblReqRowDate:
                Control: Label
                Properties:
                  Text: =If(IsBlank(ThisItem.RequestDate), "-", "Raised " & Text(ThisItem.RequestDate, "dd mmm yyyy"))
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =8
                  Y: =32
                  Width: =130
                  Height: =20

            - lblReqRowMaterial:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Title, ThisItem.MaterialID)
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =10
                  X: =143
                  Y: =8
                  Width: =205
                  Height: =24

            - lblReqRowSite:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colSites, SiteID = ThisItem.SiteID).Title, ThisItem.SiteID)
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =143
                  Y: =32
                  Width: =205
                  Height: =20

            - lblReqRowBy:
                Control: Label
                Properties:
                  Text: =ThisItem.RequestedBy
                  Color: =RGBA(23, 43, 77, 1)
                  Size: =10
                  X: =353
                  Y: =17
                  Width: =110
                  Height: =26

            - lblReqRowQty:
                Control: Label
                Properties:
                  Text: =If(Mod(Coalesce(ThisItem.RequestedQuantity, 0), 1) = 0, Text(Coalesce(ThisItem.RequestedQuantity, 0), "#,##0"), Text(Coalesce(ThisItem.RequestedQuantity, 0), "#,##0.00"))
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =11
                  X: =468
                  Y: =8
                  Width: =95
                  Height: =24

            - lblReqRowUnit:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Unit.Value, "")
                  Color: =RGBA(100, 116, 139, 1)
                  Align: =Align.Right
                  Size: =9
                  X: =468
                  Y: =32
                  Width: =95
                  Height: =20

            - lblReqRowStock:
                Control: Label
                Properties:
                  Text: =If(ThisItem.RequestStatus.Value = "Pending" || ThisItem.RequestStatus.Value = "Approved", If(Mod(Coalesce(LookUp(colInventory, MaterialID = ThisItem.MaterialID).AvailableStock, 0), 1) = 0, Text(Coalesce(LookUp(colInventory, MaterialID = ThisItem.MaterialID).AvailableStock, 0), "#,##0"), Text(Coalesce(LookUp(colInventory, MaterialID = ThisItem.MaterialID).AvailableStock, 0), "#,##0.00")), "-")
                  Color: =If((ThisItem.RequestStatus.Value = "Pending" || ThisItem.RequestStatus.Value = "Approved") && ThisItem.RequestedQuantity > Coalesce(LookUp(colInventory, MaterialID = ThisItem.MaterialID).AvailableStock, 0), RGBA(185, 28, 28, 1), RGBA(23, 43, 77, 1))
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =11
                  X: =568
                  Y: =8
                  Width: =85
                  Height: =24

            - lblReqRowStockNote:
                Control: Label
                Properties:
                  Text: =If((ThisItem.RequestStatus.Value = "Pending" || ThisItem.RequestStatus.Value = "Approved") && ThisItem.RequestedQuantity > Coalesce(LookUp(colInventory, MaterialID = ThisItem.MaterialID).AvailableStock, 0), "Short", "")
                  Color: =RGBA(185, 28, 28, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =9
                  X: =568
                  Y: =32
                  Width: =85
                  Height: =20

            - lblReqRowRequired:
                Control: Label
                Properties:
                  Text: =If(IsBlank(ThisItem.RequiredDate), "-", Text(ThisItem.RequiredDate, "dd mmm yyyy"))
                  Color: =If((ThisItem.RequestStatus.Value = "Pending" || ThisItem.RequestStatus.Value = "Approved") && !IsBlank(ThisItem.RequiredDate) && ThisItem.RequiredDate < Today(), RGBA(185, 28, 28, 1), RGBA(23, 43, 77, 1))
                  Align: =Align.Right
                  Size: =10
                  X: =658
                  Y: =8
                  Width: =95
                  Height: =24

            - lblReqRowOverdue:
                Control: Label
                Properties:
                  Text: =If((ThisItem.RequestStatus.Value = "Pending" || ThisItem.RequestStatus.Value = "Approved") && !IsBlank(ThisItem.RequiredDate) && ThisItem.RequiredDate < Today(), "Overdue", "")
                  Color: =RGBA(185, 28, 28, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =9
                  X: =658
                  Y: =32
                  Width: =95
                  Height: =20

            - lblReqRowStatus:
                Control: Label
                Properties:
                  Text: =ThisItem.RequestStatus.Value
                  Color: =Switch(ThisItem.RequestStatus.Value, "Pending", RGBA(29, 78, 216, 1), "Approved", RGBA(22, 101, 52, 1), "Rejected", RGBA(146, 64, 14, 1), "Fulfilled", RGBA(109, 40, 217, 1), "Cancelled", RGBA(153, 27, 27, 1), RGBA(71, 85, 105, 1))
                  Fill: =Switch(ThisItem.RequestStatus.Value, "Pending", RGBA(219, 234, 254, 1), "Approved", RGBA(220, 252, 231, 1), "Rejected", RGBA(254, 243, 199, 1), "Fulfilled", RGBA(237, 233, 254, 1), "Cancelled", RGBA(254, 226, 226, 1), RGBA(226, 232, 240, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =758
                  Y: =17
                  Width: =100
                  Height: =26

            - btnReqRowEdit:
                Control: Classic/Button
                Properties:
                  Text: ="Edit"
                  Fill: =RGBA(23, 43, 77, 1)
                  HoverFill: =RGBA(45, 78, 128, 1)
                  DisabledFill: =RGBA(203, 213, 225, 1)
                  Color: =Color.White
                  BorderThickness: =0
                  Size: =10
                  DisplayMode: =If(ThisItem.RequestStatus.Value = "Pending" || ThisItem.RequestStatus.Value = "Approved", DisplayMode.Edit, DisplayMode.Disabled)
                  X: =866
                  Y: =14
                  Width: =55
                  Height: =32
                  OnSelect: |-
                    =Set(varReqEditMode, true);
                    Set(varReqEditID, ThisItem.RequestID);
                    Set(varReqEditRec, ThisItem);
                    Set(varReqFormError, "");
                    Set(varReqCancelArm, false);
                    Reset(ddReqFormStatus);
                    Reset(ddReqMaterial);
                    Reset(ddReqSite);
                    Reset(txtReqQty);
                    Reset(txtReqBy);
                    Reset(dpReqDate);
                    Reset(dpReqRequired);
                    Set(varShowReqForm, true)

            - btnReqRowAction:
                Control: Classic/Button
                Properties:
                  Text: =Switch(ThisItem.RequestStatus.Value, "Pending", "Approve", "Approved", "Issue", "-")
                  Fill: =RGBA(22, 163, 74, 1)
                  HoverFill: =RGBA(21, 128, 61, 1)
                  DisabledFill: =RGBA(203, 213, 225, 1)
                  Color: =Color.White
                  BorderThickness: =0
                  Size: =9
                  DisplayMode: =If(ThisItem.RequestStatus.Value = "Pending" || ThisItem.RequestStatus.Value = "Approved", DisplayMode.Edit, DisplayMode.Disabled)
                  X: =926
                  Y: =14
                  Width: =65
                  Height: =32
                  OnSelect: |-
                    =Switch(
                        ThisItem.RequestStatus.Value,
                        "Pending",
                        IfError(
                            Patch(MaterialRequests, LookUp(MaterialRequests, RequestID = ThisItem.RequestID), {RequestStatus: {Value: "Approved"}});
                            Select(btnReqRefresh);
                            Notify(ThisItem.RequestID & " approved. Inventory is not changed until the request is issued.", NotificationType.Success),
                            Notify("Could not update the request. " & FirstError.Message, NotificationType.Error)
                        ),
                        "Approved",
                        Set(varFulfillReq, ThisItem);
                        Set(varFulfillError, "");
                        Set(varReqSaving, false);
                        Reset(dpFulfillDate);
                        Set(varShowFulfill, true)
                    )

            - btnReqRowReject:
                Control: Classic/Button
                Properties:
                  Text: ="Reject"
                  Fill: =RGBA(254, 226, 226, 1)
                  HoverFill: =RGBA(252, 165, 165, 1)
                  Color: =RGBA(153, 27, 27, 1)
                  BorderThickness: =0
                  Size: =9
                  Visible: =ThisItem.RequestStatus.Value = "Pending"
                  X: =996
                  Y: =14
                  Width: =55
                  Height: =32
                  OnSelect: |-
                    =IfError(
                        Patch(MaterialRequests, LookUp(MaterialRequests, RequestID = ThisItem.RequestID), {RequestStatus: {Value: "Rejected"}});
                        Select(btnReqRefresh);
                        Notify(ThisItem.RequestID & " rejected. Inventory was not changed.", NotificationType.Success),
                        Notify("Could not update the request. " & FirstError.Message, NotificationType.Error)
                    )

      - lblReqEmpty:
          Control: Label
          Properties:
            Text: ="No material requests match your search or filters."
            Color: =RGBA(100, 116, 139, 1)
            Align: =Align.Center
            Size: =12
            Visible: =varDataLoaded && CountRows(galRequests.AllItems) = 0
            X: =260
            Y: =380
            Width: =1070
            Height: =40

      - recReqFormDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowReqForm

      - recReqFormPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =380
            Y: =40
            Width: =620
            Height: =670
            Visible: =varShowReqForm

      - lblReqFormTitle:
          Control: Label
          Properties:
            Text: =If(varReqEditMode, "Edit Material Request", "New Material Request")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =400
            Y: =52
            Width: =560
            Height: =40
            Visible: =varShowReqForm

      - lblReqFormIDCap:
          Control: Label
          Properties:
            Text: ="Request ID"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =100
            Width: =270
            Height: =22
            Visible: =varShowReqForm

      - lblReqFormID:
          Control: Label
          Properties:
            Text: =If(varReqEditMode, varReqEditID, varNewReqID)
            Color: =RGBA(23, 43, 77, 1)
            Fill: =RGBA(241, 245, 249, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =400
            Y: =124
            Width: =270
            Height: =38
            Visible: =varShowReqForm

      - lblReqFormStatusCap:
          Control: Label
          Properties:
            Text: ="Status"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =100
            Width: =260
            Height: =22
            Visible: =varShowReqForm

      - ddReqFormStatus:
          Control: Classic/DropDown
          Properties:
            Items: =If(varReqEditMode, ["Pending", "Approved"], ["Pending"])
            Default: =If(varReqEditMode, varReqEditRec.RequestStatus.Value, "Pending")
            Size: =12
            X: =700
            Y: =124
            Width: =260
            Height: =38
            Visible: =varShowReqForm

      - lblReqFormMaterialCap:
          Control: Label
          Properties:
            Text: ="Material"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =176
            Width: =560
            Height: =22
            Visible: =varShowReqForm

      - ddReqMaterial:
          Control: Classic/DropDown
          Properties:
            Items: |-
              =ForAll(
                  Filter(colMaterials, IsActive = true || (varReqEditMode && MaterialID = varReqEditRec.MaterialID)),
                  {Value: Title & " (" & MaterialID & ")", Id: MaterialID, Name: Title}
              )
            Default: =If(varReqEditMode, Coalesce(LookUp(colMaterials, MaterialID = varReqEditRec.MaterialID).Title, "") & " (" & varReqEditRec.MaterialID & ")", "")
            Size: =12
            X: =400
            Y: =200
            Width: =560
            Height: =40
            Visible: =varShowReqForm

      - lblReqFormSiteCap:
          Control: Label
          Properties:
            Text: ="Construction Site"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =252
            Width: =560
            Height: =22
            Visible: =varShowReqForm

      - ddReqSite:
          Control: Classic/DropDown
          Properties:
            Items: |-
              =ForAll(
                  Filter(colSites, ProjectStatus.Value <> "Completed" || (varReqEditMode && SiteID = varReqEditRec.SiteID)),
                  {Value: Title & " (" & SiteID & ")", Id: SiteID, Name: Title}
              )
            Default: =If(varReqEditMode, Coalesce(LookUp(colSites, SiteID = varReqEditRec.SiteID).Title, "") & " (" & varReqEditRec.SiteID & ")", "")
            Size: =12
            X: =400
            Y: =276
            Width: =560
            Height: =40
            Visible: =varShowReqForm

      - lblReqFormQtyCap:
          Control: Label
          Properties:
            Text: ="Requested Quantity (" & Coalesce(LookUp(colMaterials, MaterialID = ddReqMaterial.Selected.Id).Unit.Value, "units") & ")"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =328
            Width: =270
            Height: =22
            Visible: =varShowReqForm

      - txtReqQty:
          Control: Classic/TextInput
          Properties:
            Default: =If(varReqEditMode, Text(varReqEditRec.RequestedQuantity), "1")
            Format: =TextFormat.Number
            Size: =12
            X: =400
            Y: =352
            Width: =270
            Height: =40
            Visible: =varShowReqForm

      - lblReqFormByCap:
          Control: Label
          Properties:
            Text: ="Requested By"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =328
            Width: =260
            Height: =22
            Visible: =varShowReqForm

      - txtReqBy:
          Control: Classic/TextInput
          Properties:
            Default: =If(varReqEditMode, varReqEditRec.RequestedBy, Coalesce(LookUp(colSites, SiteID = ddReqSite.Selected.Id).SiteEngineer, ""))
            Size: =12
            X: =700
            Y: =352
            Width: =260
            Height: =40
            Visible: =varShowReqForm

      - lblReqFormDateCap:
          Control: Label
          Properties:
            Text: ="Request Date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =404
            Width: =270
            Height: =22
            Visible: =varShowReqForm

      - dpReqDate:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =If(varReqEditMode && !IsBlank(varReqEditRec.RequestDate), varReqEditRec.RequestDate, Today())
            Size: =12
            X: =400
            Y: =428
            Width: =270
            Height: =40
            Visible: =varShowReqForm

      - lblReqFormRequiredCap:
          Control: Label
          Properties:
            Text: ="Required By Date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =404
            Width: =260
            Height: =22
            Visible: =varShowReqForm

      - dpReqRequired:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =If(varReqEditMode && !IsBlank(varReqEditRec.RequiredDate), varReqEditRec.RequiredDate, DateAdd(Today(), 7, TimeUnit.Days))
            Size: =12
            X: =700
            Y: =428
            Width: =260
            Height: =40
            Visible: =varShowReqForm

      - lblReqFormAvail:
          Control: Label
          Properties:
            Text: =If(IsBlank(ddReqMaterial.Selected.Id), "", "In stock now - " & Text(Coalesce(LookUp(colInventory, MaterialID = ddReqMaterial.Selected.Id).AvailableStock, 0)) & " " & Coalesce(LookUp(colMaterials, MaterialID = ddReqMaterial.Selected.Id).Unit.Value, "") & If(IfError(Value(txtReqQty.Text), 0) > Coalesce(LookUp(colInventory, MaterialID = ddReqMaterial.Selected.Id).AvailableStock, 0), "  (more than currently in stock, it cannot be issued until stock arrives)", ""))
            Color: =If(IfError(Value(txtReqQty.Text), 0) > Coalesce(LookUp(colInventory, MaterialID = ddReqMaterial.Selected.Id).AvailableStock, 0), RGBA(146, 64, 14, 1), RGBA(22, 101, 52, 1))
            FontWeight: =FontWeight.Semibold
            Size: =11
            X: =400
            Y: =484
            Width: =560
            Height: =30
            Visible: =varShowReqForm

      - lblReqFormNote:
          Control: Label
          Properties:
            Text: ="Approving, rejecting or cancelling a request never changes inventory. Stock leaves the store only when an Approved request is issued with the Issue button."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =400
            Y: =520
            Width: =560
            Height: =44
            Visible: =varShowReqForm

      - lblReqFormError:
          Control: Label
          Properties:
            Text: =varReqFormError
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =400
            Y: =572
            Width: =560
            Height: =30
            Visible: =varShowReqForm && !IsBlank(varReqFormError)

      - btnReqCancelRequest:
          Control: Classic/Button
          Properties:
            Text: =If(varReqCancelArm, "Click again to confirm", "Cancel Request")
            Fill: =RGBA(254, 226, 226, 1)
            HoverFill: =RGBA(252, 165, 165, 1)
            Color: =RGBA(153, 27, 27, 1)
            BorderThickness: =0
            X: =400
            Y: =640
            Width: =190
            Height: =42
            Visible: =varShowReqForm && varReqEditMode
            OnSelect: |-
              =If(
                  !varReqCancelArm,
                  Set(varReqCancelArm, true),
                  IfError(
                      Patch(MaterialRequests, LookUp(MaterialRequests, RequestID = varReqEditID), {RequestStatus: {Value: "Cancelled"}});
                      Set(varReqCancelArm, false);
                      Set(varShowReqForm, false);
                      Select(btnReqRefresh);
                      Notify("Request cancelled. Inventory was not changed.", NotificationType.Success),
                      Notify("Could not cancel the request. " & FirstError.Message, NotificationType.Error)
                  )
              )

      - btnReqFormClose:
          Control: Classic/Button
          Properties:
            Text: ="Close"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            X: =640
            Y: =640
            Width: =150
            Height: =42
            Visible: =varShowReqForm
            OnSelect: |-
              =Set(varReqCancelArm, false);
              Set(varShowReqForm, false)

      - btnReqFormSave:
          Control: Classic/Button
          Properties:
            Text: =If(varReqEditMode, "Save Changes", "Create Request")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            X: =805
            Y: =640
            Width: =175
            Height: =42
            Visible: =varShowReqForm
            OnSelect: |-
              =If(
                  IsBlank(ddReqMaterial.Selected.Id),
                  Set(varReqFormError, "Please select a material."),
                  IsBlank(ddReqSite.Selected.Id),
                  Set(varReqFormError, "Please select a construction site."),
                  !IsNumeric(txtReqQty.Text) || Value(txtReqQty.Text) <= 0,
                  Set(varReqFormError, "Requested quantity must be a number greater than 0."),
                  IsBlank(Trim(txtReqBy.Text)),
                  Set(varReqFormError, "Please enter who is requesting the material."),
                  dpReqRequired.SelectedDate < dpReqDate.SelectedDate,
                  Set(varReqFormError, "Required by date cannot be before the request date."),
                  varReqEditMode && LookUp(colRequests, RequestID = varReqEditID).RequestStatus.Value <> "Pending" && LookUp(colRequests, RequestID = varReqEditID).RequestStatus.Value <> "Approved",
                  Set(varReqFormError, "This request has already been closed and can no longer be edited. Refresh and try again."),
                  Set(varReqFormError, "");
                  IfError(
                      If(
                          varReqEditMode,
                          Patch(
                              MaterialRequests,
                              LookUp(MaterialRequests, RequestID = varReqEditID),
                              {
                                  Title: ddReqMaterial.Selected.Name & " Request - " & ddReqSite.Selected.Name,
                                  MaterialID: ddReqMaterial.Selected.Id,
                                  SiteID: ddReqSite.Selected.Id,
                                  RequestedQuantity: Value(txtReqQty.Text),
                                  RequestDate: dpReqDate.SelectedDate,
                                  RequiredDate: dpReqRequired.SelectedDate,
                                  RequestedBy: Trim(txtReqBy.Text),
                                  RequestStatus: {Value: ddReqFormStatus.Selected.Value}
                              }
                          ),
                          Patch(
                              MaterialRequests,
                              Defaults(MaterialRequests),
                              {
                                  Title: ddReqMaterial.Selected.Name & " Request - " & ddReqSite.Selected.Name,
                                  RequestID: varNewReqID,
                                  MaterialID: ddReqMaterial.Selected.Id,
                                  SiteID: ddReqSite.Selected.Id,
                                  RequestedQuantity: Value(txtReqQty.Text),
                                  RequestDate: dpReqDate.SelectedDate,
                                  RequiredDate: dpReqRequired.SelectedDate,
                                  RequestedBy: Trim(txtReqBy.Text),
                                  RequestStatus: {Value: ddReqFormStatus.Selected.Value}
                              }
                          )
                      );
                      Set(varShowReqForm, false);
                      Select(btnReqRefresh);
                      Notify("Material request saved successfully.", NotificationType.Success),
                      Notify("Could not save the request. " & FirstError.Message, NotificationType.Error)
                  )
              )

      - recFulfillDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowFulfill

      - recFulfillPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =430
            Y: =130
            Width: =520
            Height: =430
            Visible: =varShowFulfill

      - lblFulfillTitle:
          Control: Label
          Properties:
            Text: ="Issue Material to Site"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =450
            Y: =142
            Width: =480
            Height: =36
            Visible: =varShowFulfill

      - lblFulfillInfo1:
          Control: Label
          Properties:
            Text: =varFulfillReq.RequestID & " - " & Coalesce(LookUp(colMaterials, MaterialID = varFulfillReq.MaterialID).Title, varFulfillReq.MaterialID)
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =450
            Y: =182
            Width: =480
            Height: =24
            Visible: =varShowFulfill

      - lblFulfillInfo2:
          Control: Label
          Properties:
            Text: ="To " & Coalesce(LookUp(colSites, SiteID = varFulfillReq.SiteID).Title, varFulfillReq.SiteID) & "  |  Requested by " & varFulfillReq.RequestedBy
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =450
            Y: =206
            Width: =480
            Height: =22
            Visible: =varShowFulfill

      - recFulfillBox1:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =450
            Y: =240
            Width: =150
            Height: =62
            Visible: =varShowFulfill

      - lblFulfillBox1Cap:
          Control: Label
          Properties:
            Text: ="To issue"
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =460
            Y: =244
            Width: =130
            Height: =20
            Visible: =varShowFulfill

      - lblFulfillBox1Val:
          Control: Label
          Properties:
            Text: =If(Mod(Coalesce(varFulfillReq.RequestedQuantity, 0), 1) = 0, Text(Coalesce(varFulfillReq.RequestedQuantity, 0), "#,##0"), Text(Coalesce(varFulfillReq.RequestedQuantity, 0), "#,##0.00"))
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =16
            X: =460
            Y: =264
            Width: =130
            Height: =32
            Visible: =varShowFulfill

      - recFulfillBox2:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =615
            Y: =240
            Width: =150
            Height: =62
            Visible: =varShowFulfill

      - lblFulfillBox2Cap:
          Control: Label
          Properties:
            Text: ="In stock now"
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =625
            Y: =244
            Width: =130
            Height: =20
            Visible: =varShowFulfill

      - lblFulfillBox2Val:
          Control: Label
          Properties:
            Text: =If(Mod(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0), 1) = 0, Text(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0), "#,##0"), Text(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0), "#,##0.00"))
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =16
            X: =625
            Y: =264
            Width: =130
            Height: =32
            Visible: =varShowFulfill

      - recFulfillBox3:
          Control: Rectangle
          Properties:
            Fill: =If(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) >= varFulfillReq.RequestedQuantity, RGBA(220, 252, 231, 1), RGBA(254, 226, 226, 1))
            X: =780
            Y: =240
            Width: =150
            Height: =62
            Visible: =varShowFulfill

      - lblFulfillBox3Cap:
          Control: Label
          Properties:
            Text: ="Left after issue"
            Color: =If(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) >= varFulfillReq.RequestedQuantity, RGBA(22, 101, 52, 1), RGBA(153, 27, 27, 1))
            Size: =9
            X: =790
            Y: =244
            Width: =130
            Height: =20
            Visible: =varShowFulfill

      - lblFulfillBox3Val:
          Control: Label
          Properties:
            Text: =If(Mod(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) - varFulfillReq.RequestedQuantity, 1) = 0, Text(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) - varFulfillReq.RequestedQuantity, "#,##0"), Text(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) - varFulfillReq.RequestedQuantity, "#,##0.00"))
            Color: =If(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) >= varFulfillReq.RequestedQuantity, RGBA(22, 101, 52, 1), RGBA(153, 27, 27, 1))
            FontWeight: =FontWeight.Bold
            Size: =16
            X: =790
            Y: =264
            Width: =130
            Height: =32
            Visible: =varShowFulfill

      - lblFulfillDateCap:
          Control: Label
          Properties:
            Text: ="Issue date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =450
            Y: =318
            Width: =230
            Height: =22
            Visible: =varShowFulfill

      - dpFulfillDate:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =Today()
            Size: =12
            X: =450
            Y: =342
            Width: =230
            Height: =40
            Visible: =varShowFulfill

      - lblFulfillNote:
          Control: Label
          Properties:
            Text: ="Confirming adds one Stock Out transaction for this material and site, and marks the request Fulfilled. The full requested quantity is issued."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =450
            Y: =394
            Width: =480
            Height: =40
            Visible: =varShowFulfill

      - lblFulfillError:
          Control: Label
          Properties:
            Text: =If(!IsBlank(varFulfillError), varFulfillError, If(Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) < varFulfillReq.RequestedQuantity, "Not enough stock to issue this request. Receive more stock first.", ""))
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =450
            Y: =438
            Width: =480
            Height: =40
            Visible: =varShowFulfill && (!IsBlank(varFulfillError) || Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) < varFulfillReq.RequestedQuantity)

      - btnFulfillClose:
          Control: Classic/Button
          Properties:
            Text: ="Close"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            DisplayMode: =If(varReqSaving, DisplayMode.Disabled, DisplayMode.Edit)
            X: =590
            Y: =494
            Width: =150
            Height: =42
            Visible: =varShowFulfill
            OnSelect: =Set(varShowFulfill, false)

      - btnFulfillSave:
          Control: Classic/Button
          Properties:
            Text: =If(varReqSaving, "Saving...", "Confirm Issue")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            DisabledFill: =RGBA(148, 163, 184, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            DisplayMode: =If(varReqSaving || Coalesce(LookUp(colInventory, MaterialID = varFulfillReq.MaterialID).AvailableStock, 0) < varFulfillReq.RequestedQuantity, DisplayMode.Disabled, DisplayMode.Edit)
            X: =755
            Y: =494
            Width: =175
            Height: =42
            Visible: =varShowFulfill
            OnSelect: |-
              =If(
                  varReqSaving,
                  false,
                  Set(varFulfillError, "");
                  Set(varReqSaving, true);
                  Refresh(MaterialRequests);
                  Refresh(Materials);
                  Refresh(StockTransactions);
                  ClearCollect(colMaterials, Materials);
                  ClearCollect(colTransactions, StockTransactions);
                  With(
                      {
                          rq: LookUp(MaterialRequests, RequestID = varFulfillReq.RequestID),
                          newTrxID: "TRX" & Text(Coalesce(Max(colTransactions, Value(Right(TransactionID, 3))), 0) + 1, "000")
                      },
                      With(
                          {
                              avail:
                                  Coalesce(LookUp(colMaterials, MaterialID = rq.MaterialID).OpeningStock, 0) +
                                  Sum(Filter(colTransactions, MaterialID = rq.MaterialID && TransactionType.Value = "Stock In"), Quantity) +
                                  Sum(Filter(colTransactions, MaterialID = rq.MaterialID && TransactionType.Value = "Stock Return"), Quantity) -
                                  Sum(Filter(colTransactions, MaterialID = rq.MaterialID && TransactionType.Value = "Stock Out"), Quantity),
                              alreadyIssued: CountRows(Filter(colTransactions, TransactionType.Value = "Stock Out" && StartsWith(Title, rq.RequestID & " |")))
                          },
                          If(
                              rq.RequestStatus.Value <> "Approved",
                              Set(varFulfillError, "This request is no longer Approved, so it cannot be issued. Close this window and refresh.");
                              Set(varReqSaving, false),
                              alreadyIssued > 0,
                              Set(varFulfillError, "A Stock Out for this request already exists, so it was not issued again.");
                              Set(varReqSaving, false),
                              rq.RequestedQuantity > avail,
                              Set(varFulfillError, "Not enough stock. Available is " & Text(avail) & " but " & Text(rq.RequestedQuantity) & " is requested. Nothing was issued.");
                              Set(varReqSaving, false),
                              IfError(
                                  With(
                                      {
                                          trx: Patch(
                                              StockTransactions,
                                              Defaults(StockTransactions),
                                              {
                                                  Title: rq.RequestID & " | Issued " & Coalesce(LookUp(colMaterials, MaterialID = rq.MaterialID).Title, rq.MaterialID) & " - " & Coalesce(LookUp(colSites, SiteID = rq.SiteID).Title, rq.SiteID),
                                                  TransactionID: newTrxID,
                                                  MaterialID: rq.MaterialID,
                                                  SiteID: rq.SiteID,
                                                  TransactionType: {Value: "Stock Out"},
                                                  Quantity: rq.RequestedQuantity,
                                                  TransactionDate: dpFulfillDate.SelectedDate
                                              }
                                          )
                                      },
                                      IfError(
                                          Patch(MaterialRequests, rq, {RequestStatus: {Value: "Fulfilled"}});
                                          Set(varShowFulfill, false);
                                          Set(varReqSaving, false);
                                          Select(btnReqRefresh);
                                          Notify(rq.RequestID & " issued. Stock Out transaction " & newTrxID & " created.", NotificationType.Success),
                                          Set(varFulfillError, "Could not update the request, so the stock entry was undone. " & FirstError.Message);
                                          Remove(StockTransactions, trx);
                                          Set(varReqSaving, false)
                                      )
                                  ),
                                  Set(varFulfillError, "Could not create the stock entry. " & FirstError.Message);
                                  Set(varReqSaving, false)
                              )
                          )
                      )
                  )
              )
