- recMatBg:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      Height: =Parent.Height
      Width: =Parent.Width
- recMatSide:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(23, 43, 77, 1)
      Height: =Parent.Height
      Width: =230
- lblMatBrand:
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
- lblMatBrandSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(180, 195, 215, 1)
      Height: =25
      Size: =9
      Text: ="CONSTRUCTION MANAGEMENT"
      Width: =205
      X: =20
      Y: =62
- lblMatNavSection:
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
- btnMNavDashboard:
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
- btnMNavMaterials:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(59, 130, 246, 1)
      Height: =42
      HoverFill: =RGBA(59, 130, 246, 1)
      OnSelect: =Select(btnMatRefresh)
      Text: ="  Materials"
      Width: =210
      X: =10
      Y: =180
- btnMNavSuppliers:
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
- btnMNavSites:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Notify("Construction Sites screen will be connected next.", NotificationType.Information)
      Text: ="  Construction Sites"
      Width: =210
      X: =10
      Y: =276
- btnMNavPO:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(32, 59, 99, 1)
      Height: =42
      HoverFill: =RGBA(45, 78, 128, 1)
      OnSelect: =Notify("Purchase Orders screen will be connected next.", NotificationType.Information)
      Text: ="  Purchase Orders"
      Width: =210
      X: =10
      Y: =324
- btnMNavRequests:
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
- btnMNavTransactions:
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
- btnMNavReports:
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
- lblMatSideFooter:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(148, 163, 184, 1)
      Height: =30
      Size: =8
      Text: ="SiteSupplyHub | Inventory Workspace"
      Width: =205
      X: =15
      Y: =Parent.Height - 45
- lblMatPageTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =42
      Size: =26
      Text: ="Materials"
      Width: =400
      X: =260
      Y: =18
- lblMatPageSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =28
      Size: =11
      Text: =If(varDataLoaded, "Showing " & CountRows(galMaterials.AllItems) & " of " & CountRows(colInventory) & " materials", "Loading materials...")
      Width: =500
      X: =262
      Y: =60
- lblMatLastRefresh:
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
- btnMatRefresh:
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
- btnAddMaterial:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(245, 158, 11, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      HoverFill: =RGBA(217, 119, 6, 1)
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
      Text: ="+ Add Material"
      Width: =230
      X: =1100
      Y: =27
- txtMatSearch:
    Control: Classic/TextInput@2.3.2
    Properties:
      HintText: ="Search by material name or ID"
      Size: =11
      Width: =360
      X: =260
      Y: =105
- ddMatCategory:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: =colCategoryList
      Items.Value: =Value
      Size: =11
      Width: =220
      X: =635
      Y: =105
- ddMatStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: =["All Status", "In Stock", "Low Stock", "Out of Stock", "Inactive"]
      Items.Value: =Value
      Size: =11
      Width: =190
      X: =870
      Y: =105
- btnMatReset:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: |-
        =Reset(txtMatSearch);
        Reset(ddMatCategory);
        Reset(ddMatStatus)
      Text: ="Reset Filters"
      Width: =255
      X: =1075
      Y: =105
- recMatPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =590
      Width: =1070
      X: =260
      Y: =160
- recMatHeader:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(241, 245, 249, 1)
      Height: =34
      Width: =1070
      X: =260
      Y: =160
- lblHdrMaterial:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="MATERIAL"
      Width: =240
      X: =275
      Y: =166
- lblHdrAvailable:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="AVAILABLE"
      Width: =130
      X: =520
      Y: =166
- lblHdrReorder:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="REORDER AT"
      Width: =90
      X: =660
      Y: =166
- lblHdrPrice:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="UNIT PRICE"
      Width: =110
      X: =760
      Y: =166
- lblHdrValue:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="STOCK VALUE"
      Width: =130
      X: =880
      Y: =166
- lblHdrStatus:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="STATUS"
      Width: =115
      X: =1025
      Y: =166
- lblHdrAction:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="ACTION"
      Width: =170
      X: =1150
      Y: =166
- galMaterials:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =545
      Items: |-
        =SortByColumns(
            Filter(
                colInventory,
                Len(txtMatSearch.Text) = 0 || txtMatSearch.Text in Title || txtMatSearch.Text in MaterialID,
                Coalesce(ddMatCategory.Selected.Value, "All") = "All" || Category.Value = ddMatCategory.Selected.Value,
                Switch(
                    Coalesce(ddMatStatus.Selected.Value, "All Status"),
                    "All Status", true,
                    "Inactive", !IsActive,
                    IsActive && StockStatus = ddMatStatus.Selected.Value
                )
            ),
            "Title",
            SortOrder.Ascending
        )
      TemplatePadding: =2
      TemplateSize: =56
      Width: =1060
      X: =265
      Y: =200
    Children:
      - lblMatName:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =11
            Text: =ThisItem.Title
            Width: =245
            X: =8
            Y: =6
      - lblMatSub:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =ThisItem.MaterialID & " | " & ThisItem.Category.Value
            Width: =245
            X: =8
            Y: =30
      - lblMatAvailable:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =10
            Text: =Text(ThisItem.AvailableStock, "#,##0") & " " & ThisItem.Unit.Value
            Width: =130
            X: =255
            Y: =14
      - lblMatReorder:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(100, 116, 139, 1)
            Height: =26
            Size: =10
            Text: =Text(ThisItem.ReorderLevel, "#,##0")
            Width: =90
            X: =395
            Y: =14
      - lblMatPrice:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(23, 43, 77, 1)
            Height: =26
            Size: =10
            Text: ="Rs. " & Text(ThisItem.UnitPrice, "#,##0.00")
            Width: =110
            X: =495
            Y: =14
      - lblMatValue:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =10
            Text: ="Rs. " & Text(ThisItem.AvailableStock * ThisItem.UnitPrice, "#,##0")
            Width: =130
            X: =615
            Y: =14
      - lblMatStatus:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Center
            Color: =If(!ThisItem.IsActive, RGBA(71, 85, 105, 1), ThisItem.StockStatus = "Out of Stock", RGBA(153, 27, 27, 1), ThisItem.StockStatus = "Low Stock", RGBA(146, 64, 14, 1), RGBA(22, 101, 52, 1))
            Fill: =If(!ThisItem.IsActive, RGBA(226, 232, 240, 1), ThisItem.StockStatus = "Out of Stock", RGBA(254, 226, 226, 1), ThisItem.StockStatus = "Low Stock", RGBA(254, 243, 199, 1), RGBA(220, 252, 231, 1))
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =9
            Text: =If(!ThisItem.IsActive, "Inactive", ThisItem.StockStatus)
            Width: =115
            X: =765
            Y: =15
      - btnMatEdit:
          Control: Classic/Button@2.2.0
          Properties:
            BorderThickness: =0
            Color: =Color.White
            Fill: =RGBA(23, 43, 77, 1)
            Height: =32
            HoverFill: =RGBA(45, 78, 128, 1)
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
            Size: =10
            Text: ="Edit"
            Width: =100
            X: =915
            Y: =12
- lblMatEmpty:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      Size: =12
      Text: ="No materials match your search or filters."
      Visible: =varDataLoaded && CountRows(galMaterials.AllItems) = 0
      Width: =1070
      X: =260
      Y: =300
- recFormDim:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(15, 32, 63, 0.55)
      Height: =Parent.Height
      Visible: =varShowMatForm
      Width: =Parent.Width
- recFormPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =650
      Visible: =varShowMatForm
      Width: =620
      X: =380
      Y: =50
- lblFormTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Size: =20
      Text: =If(varMatEditMode, "Edit Material", "Add New Material")
      Visible: =varShowMatForm
      Width: =560
      X: =400
      Y: =65
- lblFormIDCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Material ID"
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =120
- lblFormID:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(241, 245, 249, 1)
      FontWeight: =FontWeight.Semibold
      Height: =38
      Size: =12
      Text: =If(varMatEditMode, varMatEditID, varNewMatID)
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =144
- lblFormActiveCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Status"
      Visible: =varShowMatForm
      Width: =270
      X: =700
      Y: =120
- tglFormActive:
    Control: Classic/Toggle@2.1.0
    Properties:
      Default: =If(varMatEditMode, varMatEditRec.IsActive, true)
      FalseText: ="Inactive"
      Height: =34
      TrueText: ="Active"
      Visible: =varShowMatForm
      Width: =180
      X: =700
      Y: =148
- lblFormNameCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Material Name"
      Visible: =varShowMatForm
      Width: =560
      X: =400
      Y: =196
- txtFormTitle:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varMatEditMode, varMatEditRec.Title, "")
      HintText: ="For example OPC Cement 50kg"
      Size: =12
      Visible: =varShowMatForm
      Width: =560
      X: =400
      Y: =220
- lblFormCatCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Category"
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =274
- ddFormCategory:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varMatEditMode, varMatEditRec.Category.Value, "")
      Items: =Choices(Materials.Category)
      Items.Value: =Value
      Size: =12
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =298
- lblFormUnitCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Unit"
      Visible: =varShowMatForm
      Width: =260
      X: =700
      Y: =274
- ddFormUnit:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varMatEditMode, varMatEditRec.Unit.Value, "")
      Items: =Choices(Materials.Unit)
      Items.Value: =Value
      Size: =12
      Visible: =varShowMatForm
      Width: =260
      X: =700
      Y: =298
- lblFormOpenCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Opening Stock"
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =352
- txtFormOpening:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varMatEditMode, Text(varMatEditRec.OpeningStock), "0")
      Format: =TextFormat.Number
      Size: =12
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =376
- lblFormReorderCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Reorder Level"
      Visible: =varShowMatForm
      Width: =260
      X: =700
      Y: =352
- txtFormReorder:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varMatEditMode, Text(varMatEditRec.ReorderLevel), "0")
      Format: =TextFormat.Number
      Size: =12
      Visible: =varShowMatForm
      Width: =260
      X: =700
      Y: =376
- lblFormPriceCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Unit Price (Rs.)"
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =430
- txtFormPrice:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varMatEditMode, Text(varMatEditRec.UnitPrice), "0")
      Format: =TextFormat.Number
      Size: =12
      Visible: =varShowMatForm
      Width: =270
      X: =400
      Y: =454
- lblFormNote:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =50
      Size: =9
      Text: ="Opening stock is the starting quantity. Stock In, Stock Return and Stock Out transactions are added on top of it, so changing it changes the available stock."
      Visible: =varShowMatForm
      Width: =560
      X: =400
      Y: =510
- lblFormError:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(185, 28, 28, 1)
      FontWeight: =FontWeight.Semibold
      Height: =30
      Size: =10
      Text: =varMatFormError
      Visible: =varShowMatForm && !IsBlank(varMatFormError)
      Width: =560
      X: =400
      Y: =565
- btnFormCancel:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      Height: =42
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: =Set(varShowMatForm, false)
      Text: ="Cancel"
      Visible: =varShowMatForm
      Width: =150
      X: =640
      Y: =630
- btnFormSave:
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
      Text: =If(varMatEditMode, "Save Changes", "Add Material")
      Visible: =varShowMatForm
      Width: =175
      X: =805
      Y: =630
