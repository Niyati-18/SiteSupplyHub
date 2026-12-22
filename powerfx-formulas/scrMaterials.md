Screens:
  scrMaterials:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: |-
        =Set(varShowMatForm, false);
        Set(varMatSearchText, "");
        Set(varMatCatSel, "All");
        Set(varMatStatusSel, "All Status");
        ClearCollect(colMatCatOpts, {Value: "All"});
        ForAll(
            Choices(Materials.Category),
            Collect(colMatCatOpts, {Value: ThisRecord.Value})
        );
        Select(btnMatRefresh)
    Children:
      - recMatBg:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =Parent.Width

      - recMatSide:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =230

      - lblMatBrand:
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

      - lblMatBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblMatNavSection:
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

      - btnMNavDashboard:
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

      - btnMNavMaterials:
          Control: Classic/Button
          Properties:
            Text: ="  Materials"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =180
            Width: =210
            Height: =42
            OnSelect: =Select(btnMatRefresh)

      - btnMNavSuppliers:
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

      - btnMNavSites:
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

      - btnMNavPO:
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

      - btnMNavRequests:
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

      - btnMNavTransactions:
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

      - btnMNavReports:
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

      - lblMatSideFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblMatPageTitle:
          Control: Label
          Properties:
            Text: ="Materials"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =400
            Height: =42

      - lblMatPageSub:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Showing " & CountRows(galMaterials.AllItems) & " of " & CountRows(colInventory) & " materials", "Loading materials...")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =500
            Height: =28

      - lblMatLastRefresh:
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

      - btnMatRefresh:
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

      - btnAddMaterial:
          Control: Classic/Button
          Properties:
            Text: ="+ Add Material"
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
              =Set(varMatEditMode, false);
              Set(varMatFormError, "");
              Set(varNewMatID, "MAT" & Text(Coalesce(Max(colMaterials, Value(Right(MaterialID, 3))), 0) + 1, "000"));
              Reset(txtFormTitle);
              Reset(ddFormCategory);
              Reset(ddFormUnit);
              Reset(txtFormOpening);
              Reset(txtFormReorder);
              Reset(txtFormPrice);
              Reset(tglFormActive);
              Set(varShowMatForm, true)

      - txtMatSearch:
          Control: Classic/TextInput
          Properties:
            HintText: ="Search by material name or ID"
            Size: =11
            X: =260
            Y: =105
            Width: =360
            Height: =40
            OnChange: =Set(varMatSearchText, txtMatSearch.Text)

      - ddMatCategory:
          Control: Classic/DropDown
          Properties:
            Items: =colMatCatOpts
            Size: =11
            X: =635
            Y: =105
            Width: =220
            Height: =40
            OnChange: =Set(varMatCatSel, ddMatCategory.Selected.Value)

      - ddMatStatus:
          Control: Classic/DropDown
          Properties:
            Items: =["All Status", "In Stock", "Low Stock", "Out of Stock", "Inactive"]
            Size: =11
            X: =870
            Y: =105
            Width: =190
            Height: =40
            OnChange: =Set(varMatStatusSel, ddMatStatus.Selected.Value)

      - btnMatReset:
          Control: Classic/Button
          Properties:
            Text: ="Reset Filters"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            X: =1075
            Y: =105
            Width: =255
            Height: =40
            OnSelect: |-
              =Set(varMatSearchText, "");
              Set(varMatCatSel, "All");
              Set(varMatStatusSel, "All Status");
              Reset(txtMatSearch);
              Reset(ddMatCategory);
              Reset(ddMatStatus)

      - recMatPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =160
            Width: =1070
            Height: =590

      - recMatHeader:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =260
            Y: =160
            Width: =1070
            Height: =34

      - lblHdrMaterial:
          Control: Label
          Properties:
            Text: ="MATERIAL"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =275
            Y: =166
            Width: =240
            Height: =22

      - lblHdrAvailable:
          Control: Label
          Properties:
            Text: ="AVAILABLE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =520
            Y: =166
            Width: =130
            Height: =22

      - lblHdrReorder:
          Control: Label
          Properties:
            Text: ="REORDER AT"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =660
            Y: =166
            Width: =90
            Height: =22

      - lblHdrPrice:
          Control: Label
          Properties:
            Text: ="UNIT PRICE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =760
            Y: =166
            Width: =110
            Height: =22

      - lblHdrValue:
          Control: Label
          Properties:
            Text: ="STOCK VALUE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =880
            Y: =166
            Width: =130
            Height: =22

      - lblHdrStatus:
          Control: Label
          Properties:
            Text: ="STATUS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1025
            Y: =166
            Width: =115
            Height: =22

      - lblHdrAction:
          Control: Label
          Properties:
            Text: ="ACTION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1150
            Y: =166
            Width: =170
            Height: =22

      - galMaterials:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: |-
              =With(
                  {
                      fText: Lower(Trim(Coalesce(varMatSearchText, "")))
                  },
                  SortByColumns(
                      Filter(
                          colInventory,
                          Len(fText) = 0 || fText in Lower(Title) || fText in Lower(MaterialID),
                          Coalesce(varMatCatSel, "All") = "All" || Category.Value = varMatCatSel,
                          Switch(
                              Coalesce(varMatStatusSel, "All Status"),
                              "All Status", true,
                              "Inactive", !IsActive,
                              IsActive && StockStatus = varMatStatusSel
                          )
                      ),
                      "Title",
                      SortOrder.Ascending
                  )
              )
            X: =265
            Y: =200
            Width: =1060
            Height: =545
            TemplateSize: =56
            TemplatePadding: =2
            ShowScrollbar: =true
          Children:
            - lblMatName:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =11
                  X: =8
                  Y: =6
                  Width: =245
                  Height: =24

            - lblMatSub:
                Control: Label
                Properties:
                  Text: =ThisItem.MaterialID & " | " & ThisItem.Category.Value
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =8
                  Y: =30
                  Width: =245
                  Height: =20

            - lblMatAvailable:
                Control: Label
                Properties:
                  Text: =Text(ThisItem.AvailableStock, "#,##0") & " " & ThisItem.Unit.Value
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =255
                  Y: =14
                  Width: =130
                  Height: =26

            - lblMatReorder:
                Control: Label
                Properties:
                  Text: =Text(ThisItem.ReorderLevel, "#,##0")
                  Color: =RGBA(100, 116, 139, 1)
                  Align: =Align.Right
                  Size: =10
                  X: =395
                  Y: =14
                  Width: =90
                  Height: =26

            - lblMatPrice:
                Control: Label
                Properties:
                  Text: ="Rs. " & Text(ThisItem.UnitPrice, "#,##0.00")
                  Color: =RGBA(23, 43, 77, 1)
                  Align: =Align.Right
                  Size: =10
                  X: =495
                  Y: =14
                  Width: =110
                  Height: =26

            - lblMatValue:
                Control: Label
                Properties:
                  Text: ="Rs. " & Text(ThisItem.AvailableStock * ThisItem.UnitPrice, "#,##0")
                  Color: =RGBA(22, 101, 52, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =615
                  Y: =14
                  Width: =130
                  Height: =26

            - lblMatStatus:
                Control: Label
                Properties:
                  Text: =If(!ThisItem.IsActive, "Inactive", ThisItem.StockStatus)
                  Color: =If(!ThisItem.IsActive, RGBA(71, 85, 105, 1), ThisItem.StockStatus = "Out of Stock", RGBA(153, 27, 27, 1), ThisItem.StockStatus = "Low Stock", RGBA(146, 64, 14, 1), RGBA(22, 101, 52, 1))
                  Fill: =If(!ThisItem.IsActive, RGBA(226, 232, 240, 1), ThisItem.StockStatus = "Out of Stock", RGBA(254, 226, 226, 1), ThisItem.StockStatus = "Low Stock", RGBA(254, 243, 199, 1), RGBA(220, 252, 231, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =765
                  Y: =15
                  Width: =115
                  Height: =26

            - btnMatEdit:
                Control: Classic/Button
                Properties:
                  Text: ="Edit"
                  Fill: =RGBA(23, 43, 77, 1)
                  HoverFill: =RGBA(45, 78, 128, 1)
                  Color: =Color.White
                  BorderThickness: =0
                  Size: =10
                  X: =915
                  Y: =12
                  Width: =100
                  Height: =32
                  OnSelect: |-
                    =Set(varMatEditMode, true);
                    Set(varMatEditID, ThisItem.MaterialID);
                    Set(varMatEditRec, ThisItem);
                    Set(varMatFormError, "");
                    Reset(txtFormTitle);
                    Reset(ddFormCategory);
                    Reset(ddFormUnit);
                    Reset(txtFormOpening);
                    Reset(txtFormReorder);
                    Reset(txtFormPrice);
                    Reset(tglFormActive);
                    Set(varShowMatForm, true)

      - lblMatEmpty:
          Control: Label
          Properties:
            Text: ="No materials match your search or filters."
            Color: =RGBA(100, 116, 139, 1)
            Align: =Align.Center
            Size: =12
            Visible: =varDataLoaded && CountRows(galMaterials.AllItems) = 0
            X: =260
            Y: =300
            Width: =1070
            Height: =40

      - recFormDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowMatForm

      - recFormPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =380
            Y: =50
            Width: =620
            Height: =650
            Visible: =varShowMatForm

      - lblFormTitle:
          Control: Label
          Properties:
            Text: =If(varMatEditMode, "Edit Material", "Add New Material")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =400
            Y: =65
            Width: =560
            Height: =40
            Visible: =varShowMatForm

      - lblFormIDCap:
          Control: Label
          Properties:
            Text: ="Material ID"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =120
            Width: =270
            Height: =22
            Visible: =varShowMatForm

      - lblFormID:
          Control: Label
          Properties:
            Text: =If(varMatEditMode, varMatEditID, varNewMatID)
            Color: =RGBA(23, 43, 77, 1)
            Fill: =RGBA(241, 245, 249, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =400
            Y: =144
            Width: =270
            Height: =38
            Visible: =varShowMatForm

      - lblFormActiveCap:
          Control: Label
          Properties:
            Text: ="Status"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =120
            Width: =270
            Height: =22
            Visible: =varShowMatForm

      - tglFormActive:
          Control: Classic/Toggle
          Properties:
            Default: =If(varMatEditMode, varMatEditRec.IsActive, true)
            TrueText: ="Active"
            FalseText: ="Inactive"
            X: =700
            Y: =148
            Width: =180
            Height: =34
            Visible: =varShowMatForm

      - lblFormNameCap:
          Control: Label
          Properties:
            Text: ="Material Name"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =196
            Width: =560
            Height: =22
            Visible: =varShowMatForm

      - txtFormTitle:
          Control: Classic/TextInput
          Properties:
            Default: =If(varMatEditMode, varMatEditRec.Title, "")
            HintText: ="For example OPC Cement 50kg"
            Size: =12
            X: =400
            Y: =220
            Width: =560
            Height: =40
            Visible: =varShowMatForm

      - lblFormCatCap:
          Control: Label
          Properties:
            Text: ="Category"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =274
            Width: =270
            Height: =22
            Visible: =varShowMatForm

      - ddFormCategory:
          Control: Classic/DropDown
          Properties:
            Items: =Choices(Materials.Category)
            Default: =If(varMatEditMode, varMatEditRec.Category.Value, "")
            Size: =12
            X: =400
            Y: =298
            Width: =270
            Height: =40
            Visible: =varShowMatForm

      - lblFormUnitCap:
          Control: Label
          Properties:
            Text: ="Unit"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =274
            Width: =260
            Height: =22
            Visible: =varShowMatForm

      - ddFormUnit:
          Control: Classic/DropDown
          Properties:
            Items: =Choices(Materials.Unit)
            Default: =If(varMatEditMode, varMatEditRec.Unit.Value, "")
            Size: =12
            X: =700
            Y: =298
            Width: =260
            Height: =40
            Visible: =varShowMatForm

      - lblFormOpenCap:
          Control: Label
          Properties:
            Text: ="Opening Stock"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =352
            Width: =270
            Height: =22
            Visible: =varShowMatForm

      - txtFormOpening:
          Control: Classic/TextInput
          Properties:
            Default: =If(varMatEditMode, Text(varMatEditRec.OpeningStock), "0")
            Format: =TextFormat.Number
            Size: =12
            X: =400
            Y: =376
            Width: =270
            Height: =40
            Visible: =varShowMatForm

      - lblFormReorderCap:
          Control: Label
          Properties:
            Text: ="Reorder Level"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =352
            Width: =260
            Height: =22
            Visible: =varShowMatForm

      - txtFormReorder:
          Control: Classic/TextInput
          Properties:
            Default: =If(varMatEditMode, Text(varMatEditRec.ReorderLevel), "0")
            Format: =TextFormat.Number
            Size: =12
            X: =700
            Y: =376
            Width: =260
            Height: =40
            Visible: =varShowMatForm

      - lblFormPriceCap:
          Control: Label
          Properties:
            Text: ="Unit Price (Rs.)"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =430
            Width: =270
            Height: =22
            Visible: =varShowMatForm

      - txtFormPrice:
          Control: Classic/TextInput
          Properties:
            Default: =If(varMatEditMode, Text(varMatEditRec.UnitPrice), "0")
            Format: =TextFormat.Number
            Size: =12
            X: =400
            Y: =454
            Width: =270
            Height: =40
            Visible: =varShowMatForm

      - lblFormNote:
          Control: Label
          Properties:
            Text: ="Opening stock is the starting quantity. Stock In, Stock Return and Stock Out transactions are added on top of it, so changing it changes the available stock."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =400
            Y: =510
            Width: =560
            Height: =50
            Visible: =varShowMatForm

      - lblFormError:
          Control: Label
          Properties:
            Text: =varMatFormError
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =400
            Y: =565
            Width: =560
            Height: =30
            Visible: =varShowMatForm && !IsBlank(varMatFormError)

      - btnFormCancel:
          Control: Classic/Button
          Properties:
            Text: ="Cancel"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            X: =640
            Y: =630
            Width: =150
            Height: =42
            Visible: =varShowMatForm
            OnSelect: =Set(varShowMatForm, false)

      - btnFormSave:
          Control: Classic/Button
          Properties:
            Text: =If(varMatEditMode, "Save Changes", "Add Material")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            X: =805
            Y: =630
            Width: =175
            Height: =42
            Visible: =varShowMatForm
            OnSelect: |-
              =If(
                  IsBlank(Trim(txtFormTitle.Text)),
                  Set(varMatFormError, "Please enter the material name."),
                  !IsNumeric(txtFormOpening.Text) || Value(txtFormOpening.Text) < 0,
                  Set(varMatFormError, "Opening stock must be a number, 0 or more."),
                  !IsNumeric(txtFormReorder.Text) || Value(txtFormReorder.Text) < 0,
                  Set(varMatFormError, "Reorder level must be a number, 0 or more."),
                  !IsNumeric(txtFormPrice.Text) || Value(txtFormPrice.Text) < 0,
                  Set(varMatFormError, "Unit price must be a number, 0 or more."),
                  CountRows(
                      Filter(
                          colMaterials,
                          Lower(Title) = Lower(Trim(txtFormTitle.Text)) &&
                          MaterialID <> If(varMatEditMode, varMatEditID, varNewMatID)
                      )
                  ) > 0,
                  Set(varMatFormError, "A material with this name already exists."),
                  Set(varMatFormError, "");
                  IfError(
                      If(
                          varMatEditMode,
                          Patch(
                              Materials,
                              LookUp(Materials, MaterialID = varMatEditID),
                              {
                                  Title: Trim(txtFormTitle.Text),
                                  Category: {Value: ddFormCategory.Selected.Value},
                                  Unit: {Value: ddFormUnit.Selected.Value},
                                  OpeningStock: Value(txtFormOpening.Text),
                                  ReorderLevel: Value(txtFormReorder.Text),
                                  UnitPrice: Value(txtFormPrice.Text),
                                  IsActive: tglFormActive.Value
                              }
                          ),
                          Patch(
                              Materials,
                              Defaults(Materials),
                              {
                                  Title: Trim(txtFormTitle.Text),
                                  MaterialID: varNewMatID,
                                  Category: {Value: ddFormCategory.Selected.Value},
                                  Unit: {Value: ddFormUnit.Selected.Value},
                                  OpeningStock: Value(txtFormOpening.Text),
                                  ReorderLevel: Value(txtFormReorder.Text),
                                  UnitPrice: Value(txtFormPrice.Text),
                                  IsActive: tglFormActive.Value
                              }
                          )
                      );
                      Set(varShowMatForm, false);
                      Select(btnMatRefresh);
                      Notify("Material saved successfully.", NotificationType.Success),
                      Notify("Could not save the material. " & FirstError.Message, NotificationType.Error)
                  )
              )
