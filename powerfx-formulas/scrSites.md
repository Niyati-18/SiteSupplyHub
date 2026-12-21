- recSiteBg:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      Height: =Parent.Height
      Width: =Parent.Width
- recSiteSide:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(23, 43, 77, 1)
      Height: =Parent.Height
      Width: =230
- lblSiteBrand:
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
- lblSiteBrandSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(180, 195, 215, 1)
      Height: =25
      Size: =9
      Text: ="CONSTRUCTION MANAGEMENT"
      Width: =205
      X: =20
      Y: =62
- lblSiteNavSection:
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
- btnCNavDashboard:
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
- btnCNavMaterials:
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
- btnCNavSuppliers:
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
- btnCNavSites:
    Control: Classic/Button@2.2.0
    Properties:
      Align: =Align.Left
      BorderThickness: =0
      Color: =Color.White
      Fill: =RGBA(59, 130, 246, 1)
      Height: =42
      HoverFill: =RGBA(59, 130, 246, 1)
      OnSelect: =Select(btnSiteRefresh)
      Text: ="  Construction Sites"
      Width: =210
      X: =10
      Y: =276
- btnCNavPO:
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
- btnCNavRequests:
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
- btnCNavTransactions:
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
- btnCNavReports:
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
- lblSiteSideFooter:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(148, 163, 184, 1)
      Height: =30
      Size: =8
      Text: ="SiteSupplyHub | Inventory Workspace"
      Width: =205
      X: =15
      Y: =Parent.Height - 45
- lblSitePageTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Height: =42
      Size: =26
      Text: ="Construction Sites"
      Width: =400
      X: =260
      Y: =18
- lblSitePageSub:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =28
      Size: =11
      Text: =If(varDataLoaded, "Showing " & CountRows(galSites.AllItems) & " of " & CountRows(colSites) & " sites", "Loading sites...")
      Width: =500
      X: =262
      Y: =60
- lblSiteLastRefresh:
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
- btnSiteRefresh:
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
- btnAddSite:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(245, 158, 11, 1)
      FontWeight: =FontWeight.Bold
      Height: =38
      HoverFill: =RGBA(217, 119, 6, 1)
      OnSelect: |-
        =Set(varSiteEditMode, false);
        Set(varSiteFormError, "");
        Set(varNewSiteID, "SITE" & Text(Coalesce(Max(colSites, Value(Right(SiteID, 3))), 0) + 1, "000"));
        Reset(txtSiteFormTitle);
        Reset(ddSiteFormStatus);
        Reset(txtSiteFormEngineer);
        Reset(txtSiteFormEmail);
        Reset(dpSiteFormStart);
        Reset(dpSiteFormEnd);
        Reset(txtSiteFormLocation);
        Set(varShowSiteForm, true)
      Text: ="+ Add Site"
      Width: =230
      X: =1100
      Y: =27
- txtSiteSearch:
    Control: Classic/TextInput@2.3.2
    Properties:
      HintText: ="Search by site name, ID, engineer or location"
      Size: =11
      Width: =420
      X: =260
      Y: =105
- ddSiteStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Items: =colSiteStatusList
      Items.Value: =Value
      Size: =11
      Width: =220
      X: =695
      Y: =105
- btnSiteReset:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: |-
        =Reset(txtSiteSearch);
        Reset(ddSiteStatus)
      Text: ="Reset Filters"
      Width: =150
      X: =930
      Y: =105
- recSitePanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =590
      Width: =1070
      X: =260
      Y: =160
- recSiteHeader:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(241, 245, 249, 1)
      Height: =34
      Width: =1070
      X: =260
      Y: =160
- lblSiteHdrName:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="SITE"
      Width: =230
      X: =273
      Y: =166
- lblSiteHdrEngineer:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="SITE ENGINEER"
      Width: =180
      X: =510
      Y: =166
- lblSiteHdrLocation:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="LOCATION"
      Width: =170
      X: =700
      Y: =166
- lblSiteHdrTimeline:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="TIMELINE"
      Width: =125
      X: =880
      Y: =166
- lblSiteHdrPOs:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="POs"
      Width: =40
      X: =1010
      Y: =166
- lblSiteHdrReq:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Right
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="OPEN REQ"
      Width: =55
      X: =1055
      Y: =166
- lblSiteHdrStatus:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="STATUS"
      Width: =90
      X: =1120
      Y: =166
- lblSiteHdrAction:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      FontWeight: =FontWeight.Bold
      Height: =22
      Size: =9
      Text: ="ACTION"
      Width: =70
      X: =1215
      Y: =166
- galSites:
    Control: Gallery@2.15.0
    Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
    Properties:
      Height: =545
      Items: |-
        =SortByColumns(
            Filter(
                colSites,
                Len(txtSiteSearch.Text) = 0 ||
                txtSiteSearch.Text in Title ||
                txtSiteSearch.Text in SiteID ||
                txtSiteSearch.Text in SiteEngineer ||
                txtSiteSearch.Text in Location,
                Coalesce(ddSiteStatus.Selected.Value, "All Status") = "All Status" ||
                ProjectStatus.Value = ddSiteStatus.Selected.Value
            ),
            "Title",
            SortOrder.Ascending
        )
      TemplatePadding: =2
      TemplateSize: =64
      Width: =1060
      X: =265
      Y: =200
    Children:
      - lblSiteName:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =24
            Size: =11
            Text: =ThisItem.Title
            Width: =232
            X: =8
            Y: =10
      - lblSiteID:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =ThisItem.SiteID
            Width: =232
            X: =8
            Y: =34
      - lblSiteEngineerName:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(23, 43, 77, 1)
            Height: =24
            Size: =10
            Text: =ThisItem.SiteEngineer
            Width: =185
            X: =245
            Y: =10
      - lblSiteEngineerMail:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =8
            Text: =ThisItem.SiteEngineerEmail
            Width: =185
            X: =245
            Y: =34
      - lblSiteLocation:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(71, 85, 105, 1)
            Height: =50
            Size: =9
            Text: =ThisItem.Location
            Width: =175
            X: =435
            Y: =8
      - lblSiteStart:
          Control: Label@2.5.1
          Properties:
            Color: =RGBA(100, 116, 139, 1)
            Height: =20
            Size: =9
            Text: =If(IsBlank(ThisItem.StartDate), "-", "From " & Text(ThisItem.StartDate, "dd mmm yyyy"))
            Width: =135
            X: =615
            Y: =12
      - lblSiteEnd:
          Control: Label@2.5.1
          Properties:
            Color: =If(ThisItem.ProjectStatus.Value = "Active" && !IsBlank(ThisItem.ExpectedCompletionDate) && ThisItem.ExpectedCompletionDate < Today(), RGBA(185, 28, 28, 1), RGBA(23, 43, 77, 1))
            FontWeight: =FontWeight.Semibold
            Height: =20
            Size: =9
            Text: =If(IsBlank(ThisItem.ExpectedCompletionDate), "-", "To " & Text(ThisItem.ExpectedCompletionDate, "dd mmm yyyy"))
            Width: =135
            X: =615
            Y: =34
      - lblSiteTotalPOs:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =11
            Text: =Text(CountRows(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID)))
            Width: =40
            X: =745
            Y: =19
      - lblSiteOpenReq:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Right
            Color: =RGBA(8, 145, 178, 1)
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =11
            Text: =Text(CountRows(Filter(colRequests, SiteID = ThisItem.SiteID && (RequestStatus.Value = "Pending" || RequestStatus.Value = "Approved"))))
            Width: =55
            X: =790
            Y: =19
      - lblSiteStatusBadge:
          Control: Label@2.5.1
          Properties:
            Align: =Align.Center
            Color: =If(ThisItem.ProjectStatus.Value = "Active", RGBA(29, 78, 216, 1), ThisItem.ProjectStatus.Value = "On Hold", RGBA(146, 64, 14, 1), ThisItem.ProjectStatus.Value = "Completed", RGBA(22, 101, 52, 1), RGBA(71, 85, 105, 1))
            Fill: =If(ThisItem.ProjectStatus.Value = "Active", RGBA(219, 234, 254, 1), ThisItem.ProjectStatus.Value = "On Hold", RGBA(254, 243, 199, 1), ThisItem.ProjectStatus.Value = "Completed", RGBA(220, 252, 231, 1), RGBA(226, 232, 240, 1))
            FontWeight: =FontWeight.Semibold
            Height: =26
            Size: =9
            Text: =ThisItem.ProjectStatus.Value
            Width: =90
            X: =855
            Y: =19
      - btnSiteEdit:
          Control: Classic/Button@2.2.0
          Properties:
            BorderThickness: =0
            Color: =Color.White
            Fill: =RGBA(23, 43, 77, 1)
            Height: =32
            HoverFill: =RGBA(45, 78, 128, 1)
            OnSelect: |-
              =Set(varSiteEditMode, true);
              Set(varSiteEditID, ThisItem.SiteID);
              Set(varSiteEditRec, ThisItem);
              Set(varSiteFormError, "");
              Reset(txtSiteFormTitle);
              Reset(ddSiteFormStatus);
              Reset(txtSiteFormEngineer);
              Reset(txtSiteFormEmail);
              Reset(dpSiteFormStart);
              Reset(dpSiteFormEnd);
              Reset(txtSiteFormLocation);
              Set(varShowSiteForm, true)
            Size: =10
            Text: ="Edit"
            Width: =70
            X: =955
            Y: =16
- lblSiteEmpty:
    Control: Label@2.5.1
    Properties:
      Align: =Align.Center
      Color: =RGBA(100, 116, 139, 1)
      Size: =12
      Text: ="No sites match your search or filters."
      Visible: =varDataLoaded && CountRows(galSites.AllItems) = 0
      Width: =1070
      X: =260
      Y: =300
- recSiteFormDim:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =RGBA(15, 32, 63, 0.55)
      Height: =Parent.Height
      Visible: =varShowSiteForm
      Width: =Parent.Width
- recSiteFormPanel:
    Control: Rectangle@2.3.0
    Properties:
      Fill: =Color.White
      Height: =650
      Visible: =varShowSiteForm
      Width: =620
      X: =380
      Y: =50
- lblSiteFormTitle:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      FontWeight: =FontWeight.Bold
      Size: =20
      Text: =If(varSiteEditMode, "Edit Construction Site", "Add New Construction Site")
      Visible: =varShowSiteForm
      Width: =560
      X: =400
      Y: =65
- lblSiteFormIDCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Site ID"
      Visible: =varShowSiteForm
      Width: =270
      X: =400
      Y: =120
- lblSiteFormID:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(241, 245, 249, 1)
      FontWeight: =FontWeight.Semibold
      Height: =38
      Size: =12
      Text: =If(varSiteEditMode, varSiteEditID, varNewSiteID)
      Visible: =varShowSiteForm
      Width: =270
      X: =400
      Y: =144
- lblSiteFormStatusCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Project Status"
      Visible: =varShowSiteForm
      Width: =260
      X: =700
      Y: =120
- ddSiteFormStatus:
    Control: Classic/DropDown@2.3.1
    Properties:
      Default: =If(varSiteEditMode, varSiteEditRec.ProjectStatus.Value, "Active")
      Height: =38
      Items: =Choices(ConstructionSites.ProjectStatus)
      Items.Value: =Value
      Size: =12
      Visible: =varShowSiteForm
      Width: =260
      X: =700
      Y: =144
- lblSiteFormNameCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Site Name"
      Visible: =varShowSiteForm
      Width: =560
      X: =400
      Y: =196
- txtSiteFormTitle:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSiteEditMode, varSiteEditRec.Title, "")
      HintText: ="For example Riverside Heights"
      Size: =12
      Visible: =varShowSiteForm
      Width: =560
      X: =400
      Y: =220
- lblSiteFormEngineerCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Site Engineer"
      Visible: =varShowSiteForm
      Width: =270
      X: =400
      Y: =274
- txtSiteFormEngineer:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSiteEditMode, varSiteEditRec.SiteEngineer, "")
      Size: =12
      Visible: =varShowSiteForm
      Width: =270
      X: =400
      Y: =298
- lblSiteFormEmailCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Engineer Email"
      Visible: =varShowSiteForm
      Width: =260
      X: =700
      Y: =274
- txtSiteFormEmail:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSiteEditMode, varSiteEditRec.SiteEngineerEmail, "")
      HintText: ="name@company.com"
      Size: =12
      Visible: =varShowSiteForm
      Width: =260
      X: =700
      Y: =298
- lblSiteFormStartCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Start Date"
      Visible: =varShowSiteForm
      Width: =270
      X: =400
      Y: =352
- dpSiteFormStart:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: =If(varSiteEditMode && !IsBlank(varSiteEditRec.StartDate), varSiteEditRec.StartDate, Today())
      Size: =12
      Visible: =varShowSiteForm
      Width: =270
      X: =400
      Y: =376
- lblSiteFormEndCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Expected Completion Date"
      Visible: =varShowSiteForm
      Width: =260
      X: =700
      Y: =352
- dpSiteFormEnd:
    Control: Classic/DatePicker@2.6.0
    Properties:
      DefaultDate: =If(varSiteEditMode && !IsBlank(varSiteEditRec.ExpectedCompletionDate), varSiteEditRec.ExpectedCompletionDate, DateAdd(Today(), 365, TimeUnit.Days))
      Size: =12
      Visible: =varShowSiteForm
      Width: =260
      X: =700
      Y: =376
- lblSiteFormLocationCap:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Height: =22
      Size: =10
      Text: ="Location"
      Visible: =varShowSiteForm
      Width: =560
      X: =400
      Y: =430
- txtSiteFormLocation:
    Control: Classic/TextInput@2.3.2
    Properties:
      Default: =If(varSiteEditMode, varSiteEditRec.Location, "")
      Height: =80
      HintText: ="Area, city, state"
      Mode: =TextMode.MultiLine
      Size: =12
      Visible: =varShowSiteForm
      Width: =560
      X: =400
      Y: =454
- lblSiteFormNote:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(100, 116, 139, 1)
      Size: =9
      Text: ="Sites are never deleted because purchase orders, requests and stock transactions are linked to the Site ID. To close a site, set its status to Completed."
      Visible: =varShowSiteForm
      Width: =560
      X: =400
      Y: =542
- lblSiteFormError:
    Control: Label@2.5.1
    Properties:
      Color: =RGBA(185, 28, 28, 1)
      FontWeight: =FontWeight.Semibold
      Height: =30
      Size: =10
      Text: =varSiteFormError
      Visible: =varShowSiteForm && !IsBlank(varSiteFormError)
      Width: =560
      X: =400
      Y: =588
- btnSiteFormCancel:
    Control: Classic/Button@2.2.0
    Properties:
      BorderThickness: =0
      Color: =RGBA(23, 43, 77, 1)
      Fill: =RGBA(226, 232, 240, 1)
      Height: =42
      HoverFill: =RGBA(203, 213, 225, 1)
      OnSelect: =Set(varShowSiteForm, false)
      Text: ="Cancel"
      Visible: =varShowSiteForm
      Width: =150
      X: =640
      Y: =638
- btnSiteFormSave:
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
            IsBlank(Trim(txtSiteFormTitle.Text)),
            Set(varSiteFormError, "Please enter the site name."),
            IsBlank(Trim(txtSiteFormEngineer.Text)),
            Set(varSiteFormError, "Please enter the site engineer name."),
            !IsBlank(Trim(txtSiteFormEmail.Text)) && !IsMatch(Trim(txtSiteFormEmail.Text), Match.Email),
            Set(varSiteFormError, "Please enter a valid email address or leave it blank."),
            dpSiteFormEnd.SelectedDate < dpSiteFormStart.SelectedDate,
            Set(varSiteFormError, "Expected completion date cannot be before the start date."),
            CountRows(
                Filter(
                    colSites,
                    Lower(Title) = Lower(Trim(txtSiteFormTitle.Text)) &&
                    SiteID <> If(varSiteEditMode, varSiteEditID, varNewSiteID)
                )
            ) > 0,
            Set(varSiteFormError, "A site with this name already exists."),
            Set(varSiteFormError, "");
            IfError(
                If(
                    varSiteEditMode,
                    Patch(
                        ConstructionSites,
                        LookUp(ConstructionSites, SiteID = varSiteEditID),
                        {
                            Title: Trim(txtSiteFormTitle.Text),
                            Location: txtSiteFormLocation.Text,
                            SiteEngineer: Trim(txtSiteFormEngineer.Text),
                            SiteEngineerEmail: Trim(txtSiteFormEmail.Text),
                            StartDate: dpSiteFormStart.SelectedDate,
                            ExpectedCompletionDate: dpSiteFormEnd.SelectedDate,
                            ProjectStatus: {Value: ddSiteFormStatus.Selected.Value}
                        }
                    ),
                    Patch(
                        ConstructionSites,
                        Defaults(ConstructionSites),
                        {
                            Title: Trim(txtSiteFormTitle.Text),
                            SiteID: varNewSiteID,
                            Location: txtSiteFormLocation.Text,
                            SiteEngineer: Trim(txtSiteFormEngineer.Text),
                            SiteEngineerEmail: Trim(txtSiteFormEmail.Text),
                            StartDate: dpSiteFormStart.SelectedDate,
                            ExpectedCompletionDate: dpSiteFormEnd.SelectedDate,
                            ProjectStatus: {Value: ddSiteFormStatus.Selected.Value}
                        }
                    )
                );
                Set(varShowSiteForm, false);
                Select(btnSiteRefresh);
                Notify("Site saved successfully.", NotificationType.Success),
                Notify("Could not save the site. " & FirstError.Message, NotificationType.Error)
            )
        )
      Text: =If(varSiteEditMode, "Save Changes", "Add Site")
      Visible: =varShowSiteForm
      Width: =175
      X: =805
      Y: =638
