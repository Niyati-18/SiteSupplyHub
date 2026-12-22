Screens:
  scrPurchaseOrders:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: |-
        =Set(varShowPOForm, false);
        Set(varShowRecv, false);
        Set(varPOSaving, false);
        Set(varPOSearchText, "");
        Set(varPOStatusSel, "All Status");
        ClearCollect(colPOStatusOpts, {Value: "All Status"});
        ForAll(
            Choices(PurchaseOrders.OrderStatus),
            Collect(colPOStatusOpts, {Value: ThisRecord.Value})
        );
        Select(btnPORefresh)
    Children:
      - recPOBg:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =Parent.Width

      - recPOSide:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =230

      - lblPOBrand:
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

      - lblPOBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblPONavSection:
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

      - btnPNavDashboard:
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

      - btnPNavMaterials:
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

      - btnPNavSuppliers:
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

      - btnPNavSites:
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

      - btnPNavPO:
          Control: Classic/Button
          Properties:
            Text: ="  Purchase Orders"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =324
            Width: =210
            Height: =42
            OnSelect: =Select(btnPORefresh)

      - btnPNavRequests:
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

      - btnPNavTransactions:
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

      - btnPNavReports:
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

      - lblPOSideFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblPOPageTitle:
          Control: Label
          Properties:
            Text: ="Purchase Orders"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =400
            Height: =42

      - lblPOPageSub:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Showing " & CountRows(galPO.AllItems) & " of " & CountRows(colPurchaseOrders) & " purchase orders", "Loading purchase orders...")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =500
            Height: =28

      - lblPOLastRefresh:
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

      - btnPORefresh:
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

      - btnAddPO:
          Control: Classic/Button
          Properties:
            Text: ="+ Add PO"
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

      - recPOCardTotal:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =100
            Width: =254
            Height: =72

      - barPOCardTotal:
          Control: Rectangle
          Properties:
            Fill: =RGBA(37, 99, 235, 1)
            X: =260
            Y: =100
            Width: =6
            Height: =72

      - lblPOCardTotalTitle:
          Control: Label
          Properties:
            Text: ="Total Purchase Orders"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =278
            Y: =106
            Width: =230
            Height: =22

      - lblPOCardTotalValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(colPurchaseOrders)), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =278
            Y: =130
            Width: =230
            Height: =38

      - recPOCardOpen:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =532
            Y: =100
            Width: =254
            Height: =72

      - barPOCardOpen:
          Control: Rectangle
          Properties:
            Fill: =RGBA(124, 58, 237, 1)
            X: =532
            Y: =100
            Width: =6
            Height: =72

      - lblPOCardOpenTitle:
          Control: Label
          Properties:
            Text: ="Open Orders"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =550
            Y: =106
            Width: =230
            Height: =22

      - lblPOCardOpenValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colPurchaseOrders, OrderStatus.Value = "Pending" || OrderStatus.Value = "Approved" || OrderStatus.Value = "Partially Received"))), "-")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =550
            Y: =130
            Width: =230
            Height: =38

      - recPOCardAwait:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =804
            Y: =100
            Width: =254
            Height: =72

      - barPOCardAwait:
          Control: Rectangle
          Properties:
            Fill: =RGBA(245, 158, 11, 1)
            X: =804
            Y: =100
            Width: =6
            Height: =72

      - lblPOCardAwaitTitle:
          Control: Label
          Properties:
            Text: ="Awaiting Approval"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =822
            Y: =106
            Width: =230
            Height: =22

      - lblPOCardAwaitValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, Text(CountRows(Filter(colPurchaseOrders, OrderStatus.Value = "Pending"))), "-")
            Color: =RGBA(217, 119, 6, 1)
            FontWeight: =FontWeight.Bold
            Size: =22
            X: =822
            Y: =130
            Width: =230
            Height: =38

      - recPOCardValue:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =1076
            Y: =100
            Width: =254
            Height: =72

      - barPOCardValue:
          Control: Rectangle
          Properties:
            Fill: =RGBA(22, 163, 74, 1)
            X: =1076
            Y: =100
            Width: =6
            Height: =72

      - lblPOCardValueTitle:
          Control: Label
          Properties:
            Text: ="Open Value (still to receive)"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =1094
            Y: =106
            Width: =230
            Height: =22

      - lblPOCardValueValue:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Rs. " & Text(Sum(Filter(colPurchaseOrders, OrderStatus.Value = "Pending" || OrderStatus.Value = "Approved" || OrderStatus.Value = "Partially Received"), (OrderedQuantity - Coalesce(ReceivedQuantity, 0)) * Coalesce(UnitPrice, 0)), "#,##0"), "-")
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =1094
            Y: =130
            Width: =230
            Height: =38

      - txtPOSearch:
          Control: Classic/TextInput
          Properties:
            HintText: ="Search PO ID, material, site, supplier ID"
            Size: =11
            X: =260
            Y: =186
            Width: =460
            Height: =40
            OnChange: =Set(varPOSearchText, txtPOSearch.Text)

      - ddPOStatus:
          Control: Classic/DropDown
          Properties:
            Items: =colPOStatusOpts
            Size: =11
            X: =735
            Y: =186
            Width: =230
            Height: =40
            OnChange: =Set(varPOStatusSel, ddPOStatus.Selected.Value)

      - btnPOReset:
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
              =Set(varPOSearchText, "");
              Set(varPOStatusSel, "All Status");
              Reset(txtPOSearch);
              Reset(ddPOStatus)

      - recPOPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =240
            Width: =1070
            Height: =510

      - recPOHeader:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =260
            Y: =240
            Width: =1070
            Height: =34

      - lblPOHdrPO:
          Control: Label
          Properties:
            Text: ="PURCHASE ORDER"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =273
            Y: =246
            Width: =185
            Height: =22

      - lblPOHdrSupplier:
          Control: Label
          Properties:
            Text: ="SUPPLIER AND MATERIAL"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =463
            Y: =246
            Width: =215
            Height: =22

      - lblPOHdrSite:
          Control: Label
          Properties:
            Text: ="SITE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =683
            Y: =246
            Width: =150
            Height: =22

      - lblPOHdrReceived:
          Control: Label
          Properties:
            Text: ="RECEIVED"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =840
            Y: =246
            Width: =120
            Height: =22

      - lblPOHdrValue:
          Control: Label
          Properties:
            Text: ="VALUE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =965
            Y: =246
            Width: =105
            Height: =22

      - lblPOHdrStatus:
          Control: Label
          Properties:
            Text: ="STATUS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1080
            Y: =246
            Width: =105
            Height: =22

      - lblPOHdrAction:
          Control: Label
          Properties:
            Text: ="ACTION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1190
            Y: =246
            Width: =130
            Height: =22

      - galPO:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: |-
              =With(
                  {
                      fText: Lower(Trim(Coalesce(varPOSearchText, "")))
                  },
                  SortByColumns(
                      Filter(
                          colPurchaseOrders,
                          Len(fText) = 0 ||
                          fText in Lower(PurchaseOrderID) ||
                          fText in Lower(Title) ||
                          fText in Lower(SupplierID) ||
                          fText in Lower(MaterialID) ||
                          fText in Lower(SiteID),
                          Coalesce(varPOStatusSel, "All Status") = "All Status" ||
                          OrderStatus.Value = varPOStatusSel
                      ),
                      "PurchaseOrderID",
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
            - lblPORowID:
                Control: Label
                Properties:
                  Text: =ThisItem.PurchaseOrderID
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =11
                  X: =8
                  Y: =8
                  Width: =185
                  Height: =24

            - lblPORowDue:
                Control: Label
                Properties:
                  Text: =If(IsBlank(ThisItem.ExpectedDeliveryDate), "No delivery date", "Due " & Text(ThisItem.ExpectedDeliveryDate, "dd mmm yyyy"))
                  Color: =If(!IsBlank(ThisItem.ExpectedDeliveryDate) && ThisItem.ExpectedDeliveryDate < Today() && (ThisItem.OrderStatus.Value = "Draft" || ThisItem.OrderStatus.Value = "Pending" || ThisItem.OrderStatus.Value = "Approved" || ThisItem.OrderStatus.Value = "Partially Received"), RGBA(185, 28, 28, 1), RGBA(100, 116, 139, 1))
                  Size: =9
                  X: =8
                  Y: =32
                  Width: =185
                  Height: =20

            - lblPORowSupplier:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colSuppliers, SupplierID = ThisItem.SupplierID).Title, ThisItem.SupplierID)
                  Color: =RGBA(23, 43, 77, 1)
                  Size: =10
                  X: =198
                  Y: =8
                  Width: =215
                  Height: =24

            - lblPORowMaterial:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Title, ThisItem.MaterialID)
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =198
                  Y: =32
                  Width: =215
                  Height: =20

            - lblPORowSite:
                Control: Label
                Properties:
                  Text: =Coalesce(LookUp(colSites, SiteID = ThisItem.SiteID).Title, ThisItem.SiteID)
                  Color: =RGBA(23, 43, 77, 1)
                  Size: =10
                  X: =418
                  Y: =8
                  Width: =150
                  Height: =24

            - lblPORowOrdered:
                Control: Label
                Properties:
                  Text: =If(IsBlank(ThisItem.OrderDate), "-", "Ordered " & Text(ThisItem.OrderDate, "dd mmm yyyy"))
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =418
                  Y: =32
                  Width: =150
                  Height: =20

            - lblPORowQty:
                Control: Label
                Properties:
                  Text: =If(Mod(Coalesce(ThisItem.ReceivedQuantity, 0), 1) = 0, Text(Coalesce(ThisItem.ReceivedQuantity, 0), "#,##0"), Text(Coalesce(ThisItem.ReceivedQuantity, 0), "#,##0.00")) & " / " & If(Mod(Coalesce(ThisItem.OrderedQuantity, 0), 1) = 0, Text(Coalesce(ThisItem.OrderedQuantity, 0), "#,##0"), Text(Coalesce(ThisItem.OrderedQuantity, 0), "#,##0.00")) & " " & Coalesce(LookUp(colMaterials, MaterialID = ThisItem.MaterialID).Unit.Value, "")
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =10
                  X: =575
                  Y: =8
                  Width: =125
                  Height: =24

            - recPORowBarBg:
                Control: Rectangle
                Properties:
                  Fill: =RGBA(226, 232, 240, 1)
                  X: =580
                  Y: =40
                  Width: =110
                  Height: =6

            - recPORowBar:
                Control: Rectangle
                Properties:
                  Fill: =If(Coalesce(ThisItem.ReceivedQuantity, 0) >= Coalesce(ThisItem.OrderedQuantity, 0), RGBA(22, 163, 74, 1), RGBA(59, 130, 246, 1))
                  X: =580
                  Y: =40
                  Width: =110 * Min(1, Coalesce(ThisItem.ReceivedQuantity, 0) / Max(1, Coalesce(ThisItem.OrderedQuantity, 0)))
                  Height: =6

            - lblPORowValue:
                Control: Label
                Properties:
                  Text: ="Rs. " & Text(Coalesce(ThisItem.OrderedQuantity, 0) * Coalesce(ThisItem.UnitPrice, 0), "#,##0")
                  Color: =RGBA(22, 101, 52, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =700
                  Y: =17
                  Width: =105
                  Height: =26

            - lblPORowStatus:
                Control: Label
                Properties:
                  Text: =ThisItem.OrderStatus.Value
                  Color: =Switch(ThisItem.OrderStatus.Value, "Draft", RGBA(71, 85, 105, 1), "Pending", RGBA(29, 78, 216, 1), "Approved", RGBA(109, 40, 217, 1), "Partially Received", RGBA(146, 64, 14, 1), "Received", RGBA(22, 101, 52, 1), "Cancelled", RGBA(153, 27, 27, 1), RGBA(71, 85, 105, 1))
                  Fill: =Switch(ThisItem.OrderStatus.Value, "Draft", RGBA(226, 232, 240, 1), "Pending", RGBA(219, 234, 254, 1), "Approved", RGBA(237, 233, 254, 1), "Partially Received", RGBA(254, 243, 199, 1), "Received", RGBA(220, 252, 231, 1), "Cancelled", RGBA(254, 226, 226, 1), RGBA(226, 232, 240, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =815
                  Y: =17
                  Width: =105
                  Height: =26

            - btnPORowEdit:
                Control: Classic/Button
                Properties:
                  Text: ="Edit"
                  Fill: =RGBA(23, 43, 77, 1)
                  HoverFill: =RGBA(45, 78, 128, 1)
                  DisabledFill: =RGBA(203, 213, 225, 1)
                  Color: =Color.White
                  BorderThickness: =0
                  Size: =10
                  DisplayMode: =If(Coalesce(ThisItem.ReceivedQuantity, 0) = 0 && (ThisItem.OrderStatus.Value = "Draft" || ThisItem.OrderStatus.Value = "Pending" || ThisItem.OrderStatus.Value = "Approved"), DisplayMode.Edit, DisplayMode.Disabled)
                  X: =925
                  Y: =14
                  Width: =52
                  Height: =32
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

            - btnPORowAction:
                Control: Classic/Button
                Properties:
                  Text: =Switch(ThisItem.OrderStatus.Value, "Draft", "Submit", "Pending", "Approve", "Approved", "Receive", "Partially Received", "Receive", "-")
                  Fill: =RGBA(22, 163, 74, 1)
                  HoverFill: =RGBA(21, 128, 61, 1)
                  DisabledFill: =RGBA(203, 213, 225, 1)
                  Color: =Color.White
                  BorderThickness: =0
                  Size: =9
                  DisplayMode: =If(ThisItem.OrderStatus.Value = "Received" || ThisItem.OrderStatus.Value = "Cancelled", DisplayMode.Disabled, DisplayMode.Edit)
                  X: =982
                  Y: =14
                  Width: =66
                  Height: =32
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

      - lblPOEmpty:
          Control: Label
          Properties:
            Text: ="No purchase orders match your search or filters."
            Color: =RGBA(100, 116, 139, 1)
            Align: =Align.Center
            Size: =12
            Visible: =varDataLoaded && CountRows(galPO.AllItems) = 0
            X: =260
            Y: =380
            Width: =1070
            Height: =40

      - recPOFormDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowPOForm

      - recPOFormPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =380
            Y: =40
            Width: =620
            Height: =670
            Visible: =varShowPOForm

      - lblPOFormTitle:
          Control: Label
          Properties:
            Text: =If(varPOEditMode, "Edit Purchase Order", "New Purchase Order")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =400
            Y: =52
            Width: =560
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormIDCap:
          Control: Label
          Properties:
            Text: ="Purchase Order ID"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =100
            Width: =270
            Height: =22
            Visible: =varShowPOForm

      - lblPOFormID:
          Control: Label
          Properties:
            Text: =If(varPOEditMode, varPOEditID, varNewPOID)
            Color: =RGBA(23, 43, 77, 1)
            Fill: =RGBA(241, 245, 249, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =400
            Y: =124
            Width: =270
            Height: =38
            Visible: =varShowPOForm

      - lblPOFormStatusCap:
          Control: Label
          Properties:
            Text: ="Status"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =100
            Width: =260
            Height: =22
            Visible: =varShowPOForm

      - ddPOFormStatus:
          Control: Classic/DropDown
          Properties:
            Items: =If(varPOEditMode, ["Draft", "Pending", "Approved"], ["Draft", "Pending"])
            Default: =If(varPOEditMode, varPOEditRec.OrderStatus.Value, "Draft")
            Size: =12
            X: =700
            Y: =124
            Width: =260
            Height: =38
            Visible: =varShowPOForm

      - lblPOFormSupplierCap:
          Control: Label
          Properties:
            Text: ="Supplier"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =176
            Width: =560
            Height: =22
            Visible: =varShowPOForm

      - ddPOSupplier:
          Control: Classic/DropDown
          Properties:
            Items: |-
              =ForAll(
                  Filter(colSuppliers, SupplierStatus.Value = "Active" || (varPOEditMode && SupplierID = varPOEditRec.SupplierID)),
                  {Value: Title & " (" & SupplierID & ")", Id: SupplierID, Name: Title}
              )
            Default: =If(varPOEditMode, Coalesce(LookUp(colSuppliers, SupplierID = varPOEditRec.SupplierID).Title, "") & " (" & varPOEditRec.SupplierID & ")", "")
            Size: =12
            X: =400
            Y: =200
            Width: =560
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormMaterialCap:
          Control: Label
          Properties:
            Text: ="Material"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =252
            Width: =270
            Height: =22
            Visible: =varShowPOForm

      - ddPOMaterial:
          Control: Classic/DropDown
          Properties:
            Items: |-
              =ForAll(
                  Filter(colMaterials, IsActive = true || (varPOEditMode && MaterialID = varPOEditRec.MaterialID)),
                  {Value: Title & " (" & MaterialID & ")", Id: MaterialID, Name: Title}
              )
            Default: =If(varPOEditMode, Coalesce(LookUp(colMaterials, MaterialID = varPOEditRec.MaterialID).Title, "") & " (" & varPOEditRec.MaterialID & ")", "")
            Size: =12
            X: =400
            Y: =276
            Width: =270
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormSiteCap:
          Control: Label
          Properties:
            Text: ="Construction Site"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =252
            Width: =260
            Height: =22
            Visible: =varShowPOForm

      - ddPOSite:
          Control: Classic/DropDown
          Properties:
            Items: |-
              =ForAll(
                  Filter(colSites, ProjectStatus.Value <> "Completed" || (varPOEditMode && SiteID = varPOEditRec.SiteID)),
                  {Value: Title & " (" & SiteID & ")", Id: SiteID, Name: Title}
              )
            Default: =If(varPOEditMode, Coalesce(LookUp(colSites, SiteID = varPOEditRec.SiteID).Title, "") & " (" & varPOEditRec.SiteID & ")", "")
            Size: =12
            X: =700
            Y: =276
            Width: =260
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormQtyCap:
          Control: Label
          Properties:
            Text: ="Ordered Quantity (" & Coalesce(LookUp(colMaterials, MaterialID = ddPOMaterial.Selected.Id).Unit.Value, "units") & ")"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =328
            Width: =270
            Height: =22
            Visible: =varShowPOForm

      - txtPOQty:
          Control: Classic/TextInput
          Properties:
            Default: =If(varPOEditMode, Text(varPOEditRec.OrderedQuantity), "1")
            Format: =TextFormat.Number
            Size: =12
            X: =400
            Y: =352
            Width: =270
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormPriceCap:
          Control: Label
          Properties:
            Text: ="Unit Price (Rs.)"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =328
            Width: =260
            Height: =22
            Visible: =varShowPOForm

      - txtPOPrice:
          Control: Classic/TextInput
          Properties:
            Default: =If(varPOEditMode, Text(varPOEditRec.UnitPrice), Text(Coalesce(LookUp(colMaterials, MaterialID = ddPOMaterial.Selected.Id).UnitPrice, 0)))
            Format: =TextFormat.Number
            Size: =12
            X: =700
            Y: =352
            Width: =260
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormOrderDateCap:
          Control: Label
          Properties:
            Text: ="Order Date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =404
            Width: =270
            Height: =22
            Visible: =varShowPOForm

      - dpPOOrderDate:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =If(varPOEditMode && !IsBlank(varPOEditRec.OrderDate), varPOEditRec.OrderDate, Today())
            Size: =12
            X: =400
            Y: =428
            Width: =270
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormDeliveryCap:
          Control: Label
          Properties:
            Text: ="Expected Delivery Date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =404
            Width: =260
            Height: =22
            Visible: =varShowPOForm

      - dpPODelivery:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =If(varPOEditMode && !IsBlank(varPOEditRec.ExpectedDeliveryDate), varPOEditRec.ExpectedDeliveryDate, DateAdd(Today(), 7, TimeUnit.Days))
            Size: =12
            X: =700
            Y: =428
            Width: =260
            Height: =40
            Visible: =varShowPOForm

      - lblPOFormTotal:
          Control: Label
          Properties:
            Text: ="Order value - Rs. " & Text(IfError(Value(txtPOQty.Text), 0) * IfError(Value(txtPOPrice.Text), 0), "#,##0.00")
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Bold
            Size: =14
            X: =400
            Y: =484
            Width: =560
            Height: =30
            Visible: =varShowPOForm

      - lblPOFormNote:
          Control: Label
          Properties:
            Text: ="Stock is added only when you use the Receive button on the order list. Approving or editing an order never changes inventory. Orders with received stock cannot be edited."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =400
            Y: =520
            Width: =560
            Height: =44
            Visible: =varShowPOForm

      - lblPOFormError:
          Control: Label
          Properties:
            Text: =varPOFormError
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =400
            Y: =572
            Width: =560
            Height: =30
            Visible: =varShowPOForm && !IsBlank(varPOFormError)

      - btnPOCancelOrder:
          Control: Classic/Button
          Properties:
            Text: =If(varPOCancelArm, "Click again to confirm", "Cancel Order")
            Fill: =RGBA(254, 226, 226, 1)
            HoverFill: =RGBA(252, 165, 165, 1)
            Color: =RGBA(153, 27, 27, 1)
            BorderThickness: =0
            X: =400
            Y: =640
            Width: =190
            Height: =42
            Visible: =varShowPOForm && varPOEditMode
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

      - btnPOFormCancel:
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
            Visible: =varShowPOForm
            OnSelect: |-
              =Set(varPOCancelArm, false);
              Set(varShowPOForm, false)

      - btnPOFormSave:
          Control: Classic/Button
          Properties:
            Text: =If(varPOEditMode, "Save Changes", "Create Order")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            X: =805
            Y: =640
            Width: =175
            Height: =42
            Visible: =varShowPOForm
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

      - recRecvDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowRecv

      - recRecvPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =430
            Y: =130
            Width: =520
            Height: =430
            Visible: =varShowRecv

      - lblRecvTitle:
          Control: Label
          Properties:
            Text: ="Receive Stock"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =450
            Y: =142
            Width: =480
            Height: =36
            Visible: =varShowRecv

      - lblRecvInfo1:
          Control: Label
          Properties:
            Text: =varRecvPO.PurchaseOrderID & " - " & Coalesce(LookUp(colMaterials, MaterialID = varRecvPO.MaterialID).Title, varRecvPO.MaterialID)
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =450
            Y: =182
            Width: =480
            Height: =24
            Visible: =varShowRecv

      - lblRecvInfo2:
          Control: Label
          Properties:
            Text: =Coalesce(LookUp(colSuppliers, SupplierID = varRecvPO.SupplierID).Title, varRecvPO.SupplierID) & "  to  " & Coalesce(LookUp(colSites, SiteID = varRecvPO.SiteID).Title, varRecvPO.SiteID)
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =450
            Y: =206
            Width: =480
            Height: =22
            Visible: =varShowRecv

      - recRecvBox1:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =450
            Y: =240
            Width: =150
            Height: =62
            Visible: =varShowRecv

      - lblRecvBox1Cap:
          Control: Label
          Properties:
            Text: ="Ordered"
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =460
            Y: =244
            Width: =130
            Height: =20
            Visible: =varShowRecv

      - lblRecvBox1Val:
          Control: Label
          Properties:
            Text: =If(Mod(Coalesce(varRecvPO.OrderedQuantity, 0), 1) = 0, Text(Coalesce(varRecvPO.OrderedQuantity, 0), "#,##0"), Text(Coalesce(varRecvPO.OrderedQuantity, 0), "#,##0.00"))
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =16
            X: =460
            Y: =264
            Width: =130
            Height: =32
            Visible: =varShowRecv

      - recRecvBox2:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =615
            Y: =240
            Width: =150
            Height: =62
            Visible: =varShowRecv

      - lblRecvBox2Cap:
          Control: Label
          Properties:
            Text: ="Already received"
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =625
            Y: =244
            Width: =130
            Height: =20
            Visible: =varShowRecv

      - lblRecvBox2Val:
          Control: Label
          Properties:
            Text: =If(Mod(Coalesce(varRecvPO.ReceivedQuantity, 0), 1) = 0, Text(Coalesce(varRecvPO.ReceivedQuantity, 0), "#,##0"), Text(Coalesce(varRecvPO.ReceivedQuantity, 0), "#,##0.00"))
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =16
            X: =625
            Y: =264
            Width: =130
            Height: =32
            Visible: =varShowRecv

      - recRecvBox3:
          Control: Rectangle
          Properties:
            Fill: =RGBA(220, 252, 231, 1)
            X: =780
            Y: =240
            Width: =150
            Height: =62
            Visible: =varShowRecv

      - lblRecvBox3Cap:
          Control: Label
          Properties:
            Text: ="Remaining"
            Color: =RGBA(22, 101, 52, 1)
            Size: =9
            X: =790
            Y: =244
            Width: =130
            Height: =20
            Visible: =varShowRecv

      - lblRecvBox3Val:
          Control: Label
          Properties:
            Text: =If(Mod(varRecvPO.OrderedQuantity - Coalesce(varRecvPO.ReceivedQuantity, 0), 1) = 0, Text(varRecvPO.OrderedQuantity - Coalesce(varRecvPO.ReceivedQuantity, 0), "#,##0"), Text(varRecvPO.OrderedQuantity - Coalesce(varRecvPO.ReceivedQuantity, 0), "#,##0.00"))
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Bold
            Size: =16
            X: =790
            Y: =264
            Width: =130
            Height: =32
            Visible: =varShowRecv

      - lblRecvQtyCap:
          Control: Label
          Properties:
            Text: ="Quantity received now (" & Coalesce(LookUp(colMaterials, MaterialID = varRecvPO.MaterialID).Unit.Value, "units") & ")"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =450
            Y: =318
            Width: =230
            Height: =22
            Visible: =varShowRecv

      - txtRecvQty:
          Control: Classic/TextInput
          Properties:
            Default: =Text(varRecvPO.OrderedQuantity - Coalesce(varRecvPO.ReceivedQuantity, 0))
            Format: =TextFormat.Number
            Size: =12
            X: =450
            Y: =342
            Width: =230
            Height: =40
            Visible: =varShowRecv

      - lblRecvDateCap:
          Control: Label
          Properties:
            Text: ="Receipt date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =318
            Width: =230
            Height: =22
            Visible: =varShowRecv

      - dpRecvDate:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =Today()
            Size: =12
            X: =700
            Y: =342
            Width: =230
            Height: =40
            Visible: =varShowRecv

      - lblRecvNote:
          Control: Label
          Properties:
            Text: ="Confirming adds one Stock In transaction for this material and site, and updates the received quantity on the order."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =450
            Y: =394
            Width: =480
            Height: =40
            Visible: =varShowRecv

      - lblRecvError:
          Control: Label
          Properties:
            Text: =varRecvError
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =450
            Y: =438
            Width: =480
            Height: =40
            Visible: =varShowRecv && !IsBlank(varRecvError)

      - btnRecvCancel:
          Control: Classic/Button
          Properties:
            Text: ="Close"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            DisplayMode: =If(varPOSaving, DisplayMode.Disabled, DisplayMode.Edit)
            X: =590
            Y: =494
            Width: =150
            Height: =42
            Visible: =varShowRecv
            OnSelect: =Set(varShowRecv, false)

      - btnRecvSave:
          Control: Classic/Button
          Properties:
            Text: =If(varPOSaving, "Saving...", "Confirm Receipt")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            DisabledFill: =RGBA(100, 116, 139, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            DisplayMode: =If(varPOSaving, DisplayMode.Disabled, DisplayMode.Edit)
            X: =755
            Y: =494
            Width: =175
            Height: =42
            Visible: =varShowRecv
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
