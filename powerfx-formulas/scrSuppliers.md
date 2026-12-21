- recSupBg:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      Height: =Parent.Height
      Width: =Parent.Width
- recSupSide:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(23, 43, 77, 1)
      Height: =Parent.Height
      Width: =230
- lblSupBrand:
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
- lblSupBrandSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(180, 195, 215, 1)
      Height: =25
      Size: =9
      Text: ="CONSTRUCTION MANAGEMENT"
      Width: =205
      X: =20
      Y: =62
- lblSupNavSection:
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
- btnSNavDashboard:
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
- btnSNavMaterials:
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
- btnSNavSuppliers:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(59, 130, 246, 1)
      Height: =42
      HoverFill: =RGBA(59, 130, 246, 1)
      OnSelect: =Select(btnSupRefresh)
      Text: ="  Suppliers"
      Width: =210
      X: =10
      Y: =228
- btnSNavSites:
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
- btnSNavPO:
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
- btnSNavRequests:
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
- btnSNavTransactions:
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
- btnSNavReports:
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
- lblSupSideFooter:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(148, 163, 184, 1)
      Height: =30
      Size: =8
      Text: ="SiteSupplyHub | Inventory Workspace"
      Width: =205
      X: =15
      Y: =Parent.Height - 45
- lblSupPageTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =42
      Size: =26
      Text: ="Suppliers"
      Width: =400
      X: =260
      Y: =18
- lblSupPageSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =28
      Size: =11
      Text: =If(varDataLoaded, "Showing " & CountRows(galSuppliers.AllItems) & " of " & CountRows(colSuppliers) & " suppliers", "Loading suppliers...")
      Width: =500
      X: =262
      Y: =60
- lblSupLastRefresh:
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
- btnSupRefresh:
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
- btnAddSupplier:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(245, 158, 11, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      HoverFill: =RGBA(217, 119, 6, 1)
      OnSelect: |-
        =Set(varSupEditMode, false);
        Set(varSupFormError, "");
        Set(varNewSupID, "SUP" & Text(Coalesce(Max(colSuppliers, Value(Right(SupplierID, 3))), 0) + 1, "000"));
        Reset(txtSupFormTitle);
        Reset(ddSupFormStatus);
        Reset(txtSupFormContact);
        Reset(txtSupFormPhone);
        Reset(txtSupFormEmail);
        Reset(txtSupFormCity);
        Reset(txtSupFormAddress);
        Set(varShowSupForm, true)
      Text: ="+ Add Supplier"
      Width: =230
      X: =1100
      Y: =27
- txtSupSearch:
    Control: Classic/TextInput@2.3.2
    Properties:
      HintText: ="Search by name, ID, contact or city"
      Size: =11
      Width: =420
      X: =260
      Y: =105
- ddSupStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: =colSupStatusList
      Items.Value: =Value
      Size: =11
      Width: =220
      X: =695
      Y: =105
- btnSupReset:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: |-
        =Reset(txtSupSearch);
        Reset(ddSupStatus)
      Text: ="Reset Filters"
      Width: =150
      X: =930
      Y: =105
- recSupPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =590
      Width: =1070
      X: =260
      Y: =160
- recSupHeader:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(241, 245, 249, 1)
      Height: =34
      Width: =1070
      X: =260
      Y: =160
- lblSupHdrName:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="SUPPLIER"
      Width: =230
      X: =275
      Y: =166
- lblSupHdrContact:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="CONTACT"
      Width: =185
      X: =510
      Y: =166
- lblSupHdrEmail:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="EMAIL AND CITY"
      Width: =220
      X: =705
      Y: =166
- lblSupHdrPOs:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="POs"
      Width: =50
      X: =930
      Y: =166
- lblSupHdrOpen:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="OPEN"
      Width: =50
      X: =985
      Y: =166
- lblSupHdrValue:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="ORDER VALUE"
      Width: =95
      X: =1040
      Y: =166
- lblSupHdrStatus:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="STATUS"
      Width: =85
      X: =1145
      Y: =166
- lblSupHdrAction:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="ACTION"
      Width: =70
      X: =1240
      Y: =166
- galSuppliers:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =545
      Items: |-
        =SortByColumns(
            Filter(
                colSuppliers,
                Len(txtSupSearch.Text) = 0 ||
                txtSupSearch.Text in Title ||
                txtSupSearch.Text in SupplierID ||
                txtSupSearch.Text in ContactPerson ||
                txtSupSearch.Text in City,
                Coalesce(ddSupStatus.Selected.Value, "All Status") = "All Status" ||
                SupplierStatus.Value = ddSupStatus.Selected.Value
            ),
            "Title",
            SortOrder.Ascending
        )
      TemplatePadding: =2
      TemplateSize: =60
      Width: =1060
      X: =265
      Y: =200
    Children:
      - lblSupName:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =11
            Text: =ThisItem.Title
            Width: =230
            X: =8
            Y: =8
      - lblSupSub:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =ThisItem.SupplierID
            Width: =230
            X: =8
            Y: =32
      - lblSupContact:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            Height: =24
            Size: =10
            Text: =ThisItem.ContactPerson
            Width: =185
            X: =245
            Y: =8
      - lblSupPhone:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =ThisItem.PhoneNumber
            Width: =185
            X: =245
            Y: =32
      - lblSupEmail:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            Height: =24
            Size: =10
            Text: =ThisItem.Email
            Width: =220
            X: =440
            Y: =8
      - lblSupCity:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =ThisItem.City
            Width: =220
            X: =440
            Y: =32
      - lblSupTotalPOs:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =11
            Text: =Text(CountRows(Filter(colPurchaseOrders, SupplierID = ThisItem.SupplierID)))
            Width: =50
            X: =665
            Y: =17
      - lblSupOpenPOs:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(124, 58, 237, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =11
            Text: =Text(CountRows(Filter(colPurchaseOrders, SupplierID = ThisItem.SupplierID && (OrderStatus.Value = "Pending" || OrderStatus.Value = "Approved" || OrderStatus.Value = "Partially Received"))))
            Width: =50
            X: =720
            Y: =17
      - lblSupOrderValue:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(22, 101, 52, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =10
            Text: ="Rs. " & Text(Sum(Filter(colPurchaseOrders, SupplierID = ThisItem.SupplierID && OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * UnitPrice), "#,##0")
            Width: =95
            X: =775
            Y: =17
      - lblSupStatusBadge:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Center
            Color: =If(ThisItem.SupplierStatus.Value = "Active", RGBA(22, 101, 52, 1), RGBA(71, 85, 105, 1))
            Fill: =If(ThisItem.SupplierStatus.Value = "Active", RGBA(220, 252, 231, 1), RGBA(226, 232, 240, 1))
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =9
            Text: =ThisItem.SupplierStatus.Value
            Width: =85
            X: =880
            Y: =17
      - btnSupEdit:
          Control: Classic/Button@2.2.0
          Properties:
            BorderThickness: =0
            Color: =Color.White
            Fill: =RGBA(23, 43, 77, 1)
            Height: =32
            HoverFill: =RGBA(45, 78, 128, 1)
            OnSelect: |-
              =Set(varSupEditMode, true);
              Set(varSupEditID, ThisItem.SupplierID);
              Set(varSupEditRec, ThisItem);
              Set(varSupFormError, "");
              Reset(txtSupFormTitle);
              Reset(ddSupFormStatus);
              Reset(txtSupFormContact);
              Reset(txtSupFormPhone);
              Reset(txtSupFormEmail);
              Reset(txtSupFormCity);
              Reset(txtSupFormAddress);
              Set(varShowSupForm, true)
            Size: =10
            Text: ="Edit"
            Width: =70
            X: =975
            Y: =14
- lblSupEmpty:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      Size: =12
      Text: ="No suppliers match your search or filters."
      Visible: =varDataLoaded && CountRows(galSuppliers.AllItems) = 0
      Width: =1070
      X: =260
      Y: =300
- recSupFormDim:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(15, 32, 63, 0.55)
      Height: =Parent.Height
      Visible: =varShowSupForm
      Width: =Parent.Width
- recSupFormPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =650
      Visible: =varShowSupForm
      Width: =620
      X: =380
      Y: =50
- lblSupFormTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Size: =20
      Text: =If(varSupEditMode, "Edit Supplier", "Add New Supplier")
      Visible: =varShowSupForm
      Width: =560
      X: =400
      Y: =65
- lblSupFormIDCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Supplier ID"
      Visible: =varShowSupForm
      Width: =270
      X: =400
      Y: =120
- lblSupFormID:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(241, 245, 249, 1)
      FontWeight: =FontWeight.Semibold
      Height: =38
      Size: =12
      Text: =If(varSupEditMode, varSupEditID, varNewSupID)
      Visible: =varShowSupForm
      Width: =270
      X: =400
      Y: =144
- lblSupFormStatusCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Status"
      Visible: =varShowSupForm
      Width: =260
      X: =700
      Y: =120
- ddSupFormStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varSupEditMode, varSupEditRec.SupplierStatus.Value, "Active")
      Height: =38
      Items: =Choices(Suppliers.SupplierStatus)
      Items.Value: =Value
      Size: =12
      Visible: =varShowSupForm
      Width: =260
      X: =700
      Y: =144
- lblSupFormNameCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Supplier Name"
      Visible: =varShowSupForm
      Width: =560
      X: =400
      Y: =196
- txtSupFormTitle:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSupEditMode, varSupEditRec.Title, "")
      HintText: ="For example Shree Buildmart Supplies"
      Size: =12
      Visible: =varShowSupForm
      Width: =560
      X: =400
      Y: =220
- lblSupFormContactCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Contact Person"
      Visible: =varShowSupForm
      Width: =270
      X: =400
      Y: =274
- txtSupFormContact:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSupEditMode, varSupEditRec.ContactPerson, "")
      Size: =12
      Visible: =varShowSupForm
      Width: =270
      X: =400
      Y: =298
- lblSupFormPhoneCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Phone Number"
      Visible: =varShowSupForm
      Width: =260
      X: =700
      Y: =274
- txtSupFormPhone:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSupEditMode, varSupEditRec.PhoneNumber, "")
      HintText: ="+91 90000 00000"
      Size: =12
      Visible: =varShowSupForm
      Width: =260
      X: =700
      Y: =298
- lblSupFormEmailCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Email"
      Visible: =varShowSupForm
      Width: =270
      X: =400
      Y: =352
- txtSupFormEmail:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSupEditMode, varSupEditRec.Email, "")
      HintText: ="name@company.com"
      Size: =12
      Visible: =varShowSupForm
      Width: =270
      X: =400
      Y: =376
- lblSupFormCityCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="City"
      Visible: =varShowSupForm
      Width: =260
      X: =700
      Y: =352
- txtSupFormCity:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSupEditMode, varSupEditRec.City, "Vadodara")
      Size: =12
      Visible: =varShowSupForm
      Width: =260
      X: =700
      Y: =376
- lblSupFormAddressCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Address"
      Visible: =varShowSupForm
      Width: =560
      X: =400
      Y: =430
- txtSupFormAddress:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSupEditMode, varSupEditRec.Address, "")
      Height: =80
      Mode: =TextMode.MultiLine
      Size: =12
      Visible: =varShowSupForm
      Width: =560
      X: =400
      Y: =454
- lblSupFormNote:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Size: =9
      Text: ="Suppliers are never deleted because purchase orders are linked to the Supplier ID. To stop using a supplier, change its status."
      Visible: =varShowSupForm
      Width: =560
      X: =400
      Y: =542
- lblSupFormError:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(185, 28, 28, 1)
      FontWeight: =FontWeight.Semibold
      Height: =30
      Size: =10
      Text: =varSupFormError
      Visible: =varShowSupForm && !IsBlank(varSupFormError)
      Width: =560
      X: =400
      Y: =588
- btnSupFormCancel:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      Height: =42
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: =Set(varShowSupForm, false)
      Text: ="Cancel"
      Visible: =varShowSupForm
      Width: =150
      X: =640
      Y: =638
- btnSupFormSave:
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
            IsBlank(Trim(txtSupFormTitle.Text)),
            Set(varSupFormError, "Please enter the supplier name."),
            !IsBlank(Trim(txtSupFormEmail.Text)) && !IsMatch(Trim(txtSupFormEmail.Text), Match.Email),
            Set(varSupFormError, "Please enter a valid email address or leave it blank."),
            CountRows(
                Filter(
                    colSuppliers,
                    Lower(Title) = Lower(Trim(txtSupFormTitle.Text)) &&
                    SupplierID <> If(varSupEditMode, varSupEditID, varNewSupID)
                )
            ) > 0,
            Set(varSupFormError, "A supplier with this name already exists."),
            Set(varSupFormError, "");
            IfError(
                If(
                    varSupEditMode,
                    Patch(
                        Suppliers,
                        LookUp(Suppliers, SupplierID = varSupEditID),
                        {
                            Title: Trim(txtSupFormTitle.Text),
                            ContactPerson: Trim(txtSupFormContact.Text),
                            PhoneNumber: Trim(txtSupFormPhone.Text),
                            Email: Trim(txtSupFormEmail.Text),
                            Address: txtSupFormAddress.Text,
                            City: Trim(txtSupFormCity.Text),
                            SupplierStatus: {Value: ddSupFormStatus.Selected.Value}
                        }
                    ),
                    Patch(
                        Suppliers,
                        Defaults(Suppliers),
                        {
                            Title: Trim(txtSupFormTitle.Text),
                            SupplierID: varNewSupID,
                            ContactPerson: Trim(txtSupFormContact.Text),
                            PhoneNumber: Trim(txtSupFormPhone.Text),
                            Email: Trim(txtSupFormEmail.Text),
                            Address: txtSupFormAddress.Text,
                            City: Trim(txtSupFormCity.Text),
                            SupplierStatus: {Value: ddSupFormStatus.Selected.Value}
                        }
                    )
                );
                Set(varShowSupForm, false);
                Select(btnSupRefresh);
                Notify("Supplier saved successfully.", NotificationType.Success),
                Notify("Could not save the supplier. " & FirstError.Message, NotificationType.Error)
            )
        )
      Text: =If(varSupEditMode, "Save Changes", "Add Supplier")
      Visible: =varShowSupForm
      Width: =175
      X: =805
      Y: =638
