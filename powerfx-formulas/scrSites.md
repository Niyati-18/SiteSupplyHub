Screens:
  scrSites:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: |-
        =Set(varShowSiteForm, false);
        Set(varSiteSearchText, "");
        Set(varSiteStatusSel, "All Status");
        ClearCollect(colSiteStatusOpts, {Value: "All Status"});
        ForAll(
            Choices(ConstructionSites.ProjectStatus),
            Collect(colSiteStatusOpts, {Value: ThisRecord.Value})
        );
        Select(btnSiteRefresh)
    Children:
      - recSiteBg:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =Parent.Width

      - recSiteSide:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =230

      - lblSiteBrand:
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

      - lblSiteBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblSiteNavSection:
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

      - btnCNavDashboard:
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

      - btnCNavMaterials:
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

      - btnCNavSuppliers:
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

      - btnCNavSites:
          Control: Classic/Button
          Properties:
            Text: ="  Construction Sites"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =276
            Width: =210
            Height: =42
            OnSelect: =Select(btnSiteRefresh)

      - btnCNavPO:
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

      - btnCNavRequests:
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

      - btnCNavTransactions:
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

      - btnCNavReports:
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

      - lblSiteSideFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblSitePageTitle:
          Control: Label
          Properties:
            Text: ="Construction Sites"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =400
            Height: =42

      - lblSitePageSub:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Showing " & CountRows(galSites.AllItems) & " of " & CountRows(colSites) & " sites", "Loading sites...")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =500
            Height: =28

      - lblSiteLastRefresh:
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

      - btnSiteRefresh:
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

      - btnAddSite:
          Control: Classic/Button
          Properties:
            Text: ="+ Add Site"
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

      - txtSiteSearch:
          Control: Classic/TextInput
          Properties:
            HintText: ="Search by site name, ID, engineer or location"
            Size: =11
            X: =260
            Y: =105
            Width: =420
            Height: =40
            OnChange: =Set(varSiteSearchText, txtSiteSearch.Text)

      - ddSiteStatus:
          Control: Classic/DropDown
          Properties:
            Items: =colSiteStatusOpts
            Size: =11
            X: =695
            Y: =105
            Width: =220
            Height: =40
            OnChange: =Set(varSiteStatusSel, ddSiteStatus.Selected.Value)

      - btnSiteReset:
          Control: Classic/Button
          Properties:
            Text: ="Reset Filters"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            X: =930
            Y: =105
            Width: =150
            Height: =40
            OnSelect: |-
              =Set(varSiteSearchText, "");
              Set(varSiteStatusSel, "All Status");
              Reset(txtSiteSearch);
              Reset(ddSiteStatus)

      - recSitePanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =160
            Width: =1070
            Height: =590

      - recSiteHeader:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =260
            Y: =160
            Width: =1070
            Height: =34

      - lblSiteHdrName:
          Control: Label
          Properties:
            Text: ="SITE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =273
            Y: =166
            Width: =230
            Height: =22

      - lblSiteHdrEngineer:
          Control: Label
          Properties:
            Text: ="SITE ENGINEER"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =510
            Y: =166
            Width: =180
            Height: =22

      - lblSiteHdrLocation:
          Control: Label
          Properties:
            Text: ="LOCATION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =700
            Y: =166
            Width: =170
            Height: =22

      - lblSiteHdrTimeline:
          Control: Label
          Properties:
            Text: ="TIMELINE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =880
            Y: =166
            Width: =125
            Height: =22

      - lblSiteHdrPOs:
          Control: Label
          Properties:
            Text: ="POs"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =1010
            Y: =166
            Width: =40
            Height: =22

      - lblSiteHdrReq:
          Control: Label
          Properties:
            Text: ="OPEN REQ"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =1055
            Y: =166
            Width: =55
            Height: =22

      - lblSiteHdrStatus:
          Control: Label
          Properties:
            Text: ="STATUS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1120
            Y: =166
            Width: =90
            Height: =22

      - lblSiteHdrAction:
          Control: Label
          Properties:
            Text: ="ACTION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1215
            Y: =166
            Width: =70
            Height: =22

      - galSites:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: |-
              =With(
                  {
                      fText: Lower(Trim(Coalesce(varSiteSearchText, "")))
                  },
                  SortByColumns(
                      Filter(
                          colSites,
                          Len(fText) = 0 ||
                          fText in Lower(Title) ||
                          fText in Lower(SiteID) ||
                          fText in Lower(SiteEngineer) ||
                          fText in Lower(Location),
                          Coalesce(varSiteStatusSel, "All Status") = "All Status" ||
                          ProjectStatus.Value = varSiteStatusSel
                      ),
                      "Title",
                      SortOrder.Ascending
                  )
              )
            X: =265
            Y: =200
            Width: =1060
            Height: =545
            TemplateSize: =64
            TemplatePadding: =2
            ShowScrollbar: =true
          Children:
            - lblSiteName:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =11
                  X: =8
                  Y: =10
                  Width: =232
                  Height: =24

            - lblSiteID:
                Control: Label
                Properties:
                  Text: =ThisItem.SiteID
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =8
                  Y: =34
                  Width: =232
                  Height: =20

            - lblSiteEngineerName:
                Control: Label
                Properties:
                  Text: =ThisItem.SiteEngineer
                  Color: =RGBA(23, 43, 77, 1)
                  Size: =10
                  X: =245
                  Y: =10
                  Width: =185
                  Height: =24

            - lblSiteEngineerMail:
                Control: Label
                Properties:
                  Text: =ThisItem.SiteEngineerEmail
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =8
                  X: =245
                  Y: =34
                  Width: =185
                  Height: =20

            - lblSiteLocation:
                Control: Label
                Properties:
                  Text: =ThisItem.Location
                  Color: =RGBA(71, 85, 105, 1)
                  Size: =9
                  X: =435
                  Y: =8
                  Width: =175
                  Height: =50

            - lblSiteStart:
                Control: Label
                Properties:
                  Text: =If(IsBlank(ThisItem.StartDate), "-", "From " & Text(ThisItem.StartDate, "dd mmm yyyy"))
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =615
                  Y: =12
                  Width: =135
                  Height: =20

            - lblSiteEnd:
                Control: Label
                Properties:
                  Text: =If(IsBlank(ThisItem.ExpectedCompletionDate), "-", "To " & Text(ThisItem.ExpectedCompletionDate, "dd mmm yyyy"))
                  Color: =If(ThisItem.ProjectStatus.Value = "Active" && !IsBlank(ThisItem.ExpectedCompletionDate) && ThisItem.ExpectedCompletionDate < Today(), RGBA(185, 28, 28, 1), RGBA(23, 43, 77, 1))
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =615
                  Y: =34
                  Width: =135
                  Height: =20

            - lblSiteTotalPOs:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colPurchaseOrders, SiteID = ThisItem.SiteID)))
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =11
                  X: =745
                  Y: =19
                  Width: =40
                  Height: =26

            - lblSiteOpenReq:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colRequests, SiteID = ThisItem.SiteID && (RequestStatus.Value = "Pending" || RequestStatus.Value = "Approved"))))
                  Color: =RGBA(8, 145, 178, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =11
                  X: =790
                  Y: =19
                  Width: =55
                  Height: =26

            - lblSiteStatusBadge:
                Control: Label
                Properties:
                  Text: =ThisItem.ProjectStatus.Value
                  Color: =If(ThisItem.ProjectStatus.Value = "Active", RGBA(29, 78, 216, 1), ThisItem.ProjectStatus.Value = "On Hold", RGBA(146, 64, 14, 1), ThisItem.ProjectStatus.Value = "Completed", RGBA(22, 101, 52, 1), RGBA(71, 85, 105, 1))
                  Fill: =If(ThisItem.ProjectStatus.Value = "Active", RGBA(219, 234, 254, 1), ThisItem.ProjectStatus.Value = "On Hold", RGBA(254, 243, 199, 1), ThisItem.ProjectStatus.Value = "Completed", RGBA(220, 252, 231, 1), RGBA(226, 232, 240, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =855
                  Y: =19
                  Width: =90
                  Height: =26

            - btnSiteEdit:
                Control: Classic/Button
                Properties:
                  Text: ="Edit"
                  Fill: =RGBA(23, 43, 77, 1)
                  HoverFill: =RGBA(45, 78, 128, 1)
                  Color: =Color.White
                  BorderThickness: =0
                  Size: =10
                  X: =955
                  Y: =16
                  Width: =70
                  Height: =32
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

      - lblSiteEmpty:
          Control: Label
          Properties:
            Text: ="No sites match your search or filters."
            Color: =RGBA(100, 116, 139, 1)
            Align: =Align.Center
            Size: =12
            Visible: =varDataLoaded && CountRows(galSites.AllItems) = 0
            X: =260
            Y: =300
            Width: =1070
            Height: =40

      - recSiteFormDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowSiteForm

      - recSiteFormPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =380
            Y: =50
            Width: =620
            Height: =650
            Visible: =varShowSiteForm

      - lblSiteFormTitle:
          Control: Label
          Properties:
            Text: =If(varSiteEditMode, "Edit Construction Site", "Add New Construction Site")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =400
            Y: =65
            Width: =560
            Height: =40
            Visible: =varShowSiteForm

      - lblSiteFormIDCap:
          Control: Label
          Properties:
            Text: ="Site ID"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =120
            Width: =270
            Height: =22
            Visible: =varShowSiteForm

      - lblSiteFormID:
          Control: Label
          Properties:
            Text: =If(varSiteEditMode, varSiteEditID, varNewSiteID)
            Color: =RGBA(23, 43, 77, 1)
            Fill: =RGBA(241, 245, 249, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =400
            Y: =144
            Width: =270
            Height: =38
            Visible: =varShowSiteForm

      - lblSiteFormStatusCap:
          Control: Label
          Properties:
            Text: ="Project Status"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =120
            Width: =260
            Height: =22
            Visible: =varShowSiteForm

      - ddSiteFormStatus:
          Control: Classic/DropDown
          Properties:
            Items: =Choices(ConstructionSites.ProjectStatus)
            Default: =If(varSiteEditMode, varSiteEditRec.ProjectStatus.Value, "Active")
            Size: =12
            X: =700
            Y: =144
            Width: =260
            Height: =38
            Visible: =varShowSiteForm

      - lblSiteFormNameCap:
          Control: Label
          Properties:
            Text: ="Site Name"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =196
            Width: =560
            Height: =22
            Visible: =varShowSiteForm

      - txtSiteFormTitle:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSiteEditMode, varSiteEditRec.Title, "")
            HintText: ="For example Riverside Heights"
            Size: =12
            X: =400
            Y: =220
            Width: =560
            Height: =40
            Visible: =varShowSiteForm

      - lblSiteFormEngineerCap:
          Control: Label
          Properties:
            Text: ="Site Engineer"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =274
            Width: =270
            Height: =22
            Visible: =varShowSiteForm

      - txtSiteFormEngineer:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSiteEditMode, varSiteEditRec.SiteEngineer, "")
            Size: =12
            X: =400
            Y: =298
            Width: =270
            Height: =40
            Visible: =varShowSiteForm

      - lblSiteFormEmailCap:
          Control: Label
          Properties:
            Text: ="Engineer Email"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =274
            Width: =260
            Height: =22
            Visible: =varShowSiteForm

      - txtSiteFormEmail:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSiteEditMode, varSiteEditRec.SiteEngineerEmail, "")
            HintText: ="name@company.com"
            Size: =12
            X: =700
            Y: =298
            Width: =260
            Height: =40
            Visible: =varShowSiteForm

      - lblSiteFormStartCap:
          Control: Label
          Properties:
            Text: ="Start Date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =352
            Width: =270
            Height: =22
            Visible: =varShowSiteForm

      - dpSiteFormStart:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =If(varSiteEditMode && !IsBlank(varSiteEditRec.StartDate), varSiteEditRec.StartDate, Today())
            Size: =12
            X: =400
            Y: =376
            Width: =270
            Height: =40
            Visible: =varShowSiteForm

      - lblSiteFormEndCap:
          Control: Label
          Properties:
            Text: ="Expected Completion Date"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =352
            Width: =260
            Height: =22
            Visible: =varShowSiteForm

      - dpSiteFormEnd:
          Control: Classic/DatePicker
          Properties:
            DefaultDate: =If(varSiteEditMode && !IsBlank(varSiteEditRec.ExpectedCompletionDate), varSiteEditRec.ExpectedCompletionDate, DateAdd(Today(), 365, TimeUnit.Days))
            Size: =12
            X: =700
            Y: =376
            Width: =260
            Height: =40
            Visible: =varShowSiteForm

      - lblSiteFormLocationCap:
          Control: Label
          Properties:
            Text: ="Location"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =430
            Width: =560
            Height: =22
            Visible: =varShowSiteForm

      - txtSiteFormLocation:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSiteEditMode, varSiteEditRec.Location, "")
            Mode: =TextMode.MultiLine
            HintText: ="Area, city, state"
            Size: =12
            X: =400
            Y: =454
            Width: =560
            Height: =80
            Visible: =varShowSiteForm

      - lblSiteFormNote:
          Control: Label
          Properties:
            Text: ="Sites are never deleted because purchase orders, requests and stock transactions are linked to the Site ID. To close a site, set its status to Completed."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =400
            Y: =542
            Width: =560
            Height: =40
            Visible: =varShowSiteForm

      - lblSiteFormError:
          Control: Label
          Properties:
            Text: =varSiteFormError
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =400
            Y: =588
            Width: =560
            Height: =30
            Visible: =varShowSiteForm && !IsBlank(varSiteFormError)

      - btnSiteFormCancel:
          Control: Classic/Button
          Properties:
            Text: ="Cancel"
            Fill: =RGBA(226, 232, 240, 1)
            HoverFill: =RGBA(203, 213, 225, 1)
            Color: =RGBA(23, 43, 77, 1)
            BorderThickness: =0
            X: =640
            Y: =638
            Width: =150
            Height: =42
            Visible: =varShowSiteForm
            OnSelect: =Set(varShowSiteForm, false)

      - btnSiteFormSave:
          Control: Classic/Button
          Properties:
            Text: =If(varSiteEditMode, "Save Changes", "Add Site")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            X: =805
            Y: =638
            Width: =175
            Height: =42
            Visible: =varShowSiteForm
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
