Screens:
  scrSuppliers:
    Properties:
      Fill: =RGBA(244, 246, 250, 1)
      OnVisible: |-
        =Set(varShowSupForm, false);
        Set(varSupSearchText, "");
        Set(varSupStatusSel, "All Status");
        ClearCollect(colSupStatusOpts, {Value: "All Status"});
        ForAll(
            Choices(Suppliers.SupplierStatus),
            Collect(colSupStatusOpts, {Value: ThisRecord.Value})
        );
        Select(btnSupRefresh)
    Children:
      - recSupBg:
          Control: Rectangle
          Properties:
            Fill: =RGBA(244, 246, 250, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =Parent.Width

      - recSupSide:
          Control: Rectangle
          Properties:
            Fill: =RGBA(23, 43, 77, 1)
            X: =0
            Y: =0
            Height: =Parent.Height
            Width: =230

      - lblSupBrand:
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

      - lblSupBrandSub:
          Control: Label
          Properties:
            Text: ="CONSTRUCTION MANAGEMENT"
            Color: =RGBA(180, 195, 215, 1)
            Size: =9
            X: =20
            Y: =62
            Width: =205
            Height: =25

      - lblSupNavSection:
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

      - btnSNavDashboard:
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

      - btnSNavMaterials:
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

      - btnSNavSuppliers:
          Control: Classic/Button
          Properties:
            Text: ="  Suppliers"
            Align: =Align.Left
            Fill: =RGBA(59, 130, 246, 1)
            HoverFill: =RGBA(59, 130, 246, 1)
            Color: =Color.White
            BorderThickness: =0
            FontWeight: =FontWeight.Semibold
            X: =10
            Y: =228
            Width: =210
            Height: =42
            OnSelect: =Select(btnSupRefresh)

      - btnSNavSites:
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

      - btnSNavPO:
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

      - btnSNavRequests:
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

      - btnSNavTransactions:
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

      - btnSNavReports:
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

      - lblSupSideFooter:
          Control: Label
          Properties:
            Text: ="SiteSupplyHub | Inventory Workspace"
            Color: =RGBA(148, 163, 184, 1)
            Size: =8
            X: =15
            Y: =Parent.Height - 45
            Width: =205
            Height: =30

      - lblSupPageTitle:
          Control: Label
          Properties:
            Text: ="Suppliers"
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =26
            X: =260
            Y: =18
            Width: =400
            Height: =42

      - lblSupPageSub:
          Control: Label
          Properties:
            Text: =If(varDataLoaded, "Showing " & CountRows(galSuppliers.AllItems) & " of " & CountRows(colSuppliers) & " suppliers", "Loading suppliers...")
            Color: =RGBA(100, 116, 139, 1)
            Size: =11
            X: =262
            Y: =60
            Width: =500
            Height: =28

      - lblSupLastRefresh:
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

      - btnSupRefresh:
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

      - btnAddSupplier:
          Control: Classic/Button
          Properties:
            Text: ="+ Add Supplier"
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

      - txtSupSearch:
          Control: Classic/TextInput
          Properties:
            HintText: ="Search by name, ID, contact or city"
            Size: =11
            X: =260
            Y: =105
            Width: =420
            Height: =40
            OnChange: =Set(varSupSearchText, txtSupSearch.Text)

      - ddSupStatus:
          Control: Classic/DropDown
          Properties:
            Items: =colSupStatusOpts
            Size: =11
            X: =695
            Y: =105
            Width: =220
            Height: =40
            OnChange: =Set(varSupStatusSel, ddSupStatus.Selected.Value)

      - btnSupReset:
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
              =Set(varSupSearchText, "");
              Set(varSupStatusSel, "All Status");
              Reset(txtSupSearch);
              Reset(ddSupStatus)

      - recSupPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =260
            Y: =160
            Width: =1070
            Height: =590

      - recSupHeader:
          Control: Rectangle
          Properties:
            Fill: =RGBA(241, 245, 249, 1)
            X: =260
            Y: =160
            Width: =1070
            Height: =34

      - lblSupHdrName:
          Control: Label
          Properties:
            Text: ="SUPPLIER"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =275
            Y: =166
            Width: =230
            Height: =22

      - lblSupHdrContact:
          Control: Label
          Properties:
            Text: ="CONTACT"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =510
            Y: =166
            Width: =185
            Height: =22

      - lblSupHdrEmail:
          Control: Label
          Properties:
            Text: ="EMAIL AND CITY"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Size: =9
            X: =705
            Y: =166
            Width: =220
            Height: =22

      - lblSupHdrPOs:
          Control: Label
          Properties:
            Text: ="POs"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =930
            Y: =166
            Width: =50
            Height: =22

      - lblSupHdrOpen:
          Control: Label
          Properties:
            Text: ="OPEN"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =985
            Y: =166
            Width: =50
            Height: =22

      - lblSupHdrValue:
          Control: Label
          Properties:
            Text: ="ORDER VALUE"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Right
            Size: =9
            X: =1040
            Y: =166
            Width: =95
            Height: =22

      - lblSupHdrStatus:
          Control: Label
          Properties:
            Text: ="STATUS"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1145
            Y: =166
            Width: =85
            Height: =22

      - lblSupHdrAction:
          Control: Label
          Properties:
            Text: ="ACTION"
            Color: =RGBA(100, 116, 139, 1)
            FontWeight: =FontWeight.Bold
            Align: =Align.Center
            Size: =9
            X: =1240
            Y: =166
            Width: =70
            Height: =22

      - galSuppliers:
          Control: Gallery
          Variant: BrowseLayout_Vertical_TwoTextOneImageVariant_ver5.0
          Properties:
            Items: |-
              =With(
                  {
                      fText: Lower(Trim(Coalesce(varSupSearchText, "")))
                  },
                  SortByColumns(
                      Filter(
                          colSuppliers,
                          Len(fText) = 0 ||
                          fText in Lower(Title) ||
                          fText in Lower(SupplierID) ||
                          fText in Lower(ContactPerson) ||
                          fText in Lower(City),
                          Coalesce(varSupStatusSel, "All Status") = "All Status" ||
                          SupplierStatus.Value = varSupStatusSel
                      ),
                      "Title",
                      SortOrder.Ascending
                  )
              )
            X: =265
            Y: =200
            Width: =1060
            Height: =545
            TemplateSize: =60
            TemplatePadding: =2
            ShowScrollbar: =true
          Children:
            - lblSupName:
                Control: Label
                Properties:
                  Text: =ThisItem.Title
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Size: =11
                  X: =8
                  Y: =8
                  Width: =230
                  Height: =24

            - lblSupSub:
                Control: Label
                Properties:
                  Text: =ThisItem.SupplierID
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =8
                  Y: =32
                  Width: =230
                  Height: =20

            - lblSupContact:
                Control: Label
                Properties:
                  Text: =ThisItem.ContactPerson
                  Color: =RGBA(23, 43, 77, 1)
                  Size: =10
                  X: =245
                  Y: =8
                  Width: =185
                  Height: =24

            - lblSupPhone:
                Control: Label
                Properties:
                  Text: =ThisItem.PhoneNumber
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =245
                  Y: =32
                  Width: =185
                  Height: =20

            - lblSupEmail:
                Control: Label
                Properties:
                  Text: =ThisItem.Email
                  Color: =RGBA(23, 43, 77, 1)
                  Size: =10
                  X: =440
                  Y: =8
                  Width: =220
                  Height: =24

            - lblSupCity:
                Control: Label
                Properties:
                  Text: =ThisItem.City
                  Color: =RGBA(100, 116, 139, 1)
                  Size: =9
                  X: =440
                  Y: =32
                  Width: =220
                  Height: =20

            - lblSupTotalPOs:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colPurchaseOrders, SupplierID = ThisItem.SupplierID)))
                  Color: =RGBA(23, 43, 77, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =11
                  X: =665
                  Y: =17
                  Width: =50
                  Height: =26

            - lblSupOpenPOs:
                Control: Label
                Properties:
                  Text: =Text(CountRows(Filter(colPurchaseOrders, SupplierID = ThisItem.SupplierID && (OrderStatus.Value = "Pending" || OrderStatus.Value = "Approved" || OrderStatus.Value = "Partially Received"))))
                  Color: =RGBA(124, 58, 237, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =11
                  X: =720
                  Y: =17
                  Width: =50
                  Height: =26

            - lblSupOrderValue:
                Control: Label
                Properties:
                  Text: ="Rs. " & Text(Sum(Filter(colPurchaseOrders, SupplierID = ThisItem.SupplierID && OrderStatus.Value <> "Cancelled" && OrderStatus.Value <> "Draft"), OrderedQuantity * UnitPrice), "#,##0")
                  Color: =RGBA(22, 101, 52, 1)
                  FontWeight: =FontWeight.Semibold
                  Align: =Align.Right
                  Size: =10
                  X: =775
                  Y: =17
                  Width: =95
                  Height: =26

            - lblSupStatusBadge:
                Control: Label
                Properties:
                  Text: =ThisItem.SupplierStatus.Value
                  Color: =If(ThisItem.SupplierStatus.Value = "Active", RGBA(22, 101, 52, 1), RGBA(71, 85, 105, 1))
                  Fill: =If(ThisItem.SupplierStatus.Value = "Active", RGBA(220, 252, 231, 1), RGBA(226, 232, 240, 1))
                  Align: =Align.Center
                  FontWeight: =FontWeight.Semibold
                  Size: =9
                  X: =880
                  Y: =17
                  Width: =85
                  Height: =26

            - btnSupEdit:
                Control: Classic/Button
                Properties:
                  Text: ="Edit"
                  Fill: =RGBA(23, 43, 77, 1)
                  HoverFill: =RGBA(45, 78, 128, 1)
                  Color: =Color.White
                  BorderThickness: =0
                  Size: =10
                  X: =975
                  Y: =14
                  Width: =70
                  Height: =32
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

      - lblSupEmpty:
          Control: Label
          Properties:
            Text: ="No suppliers match your search or filters."
            Color: =RGBA(100, 116, 139, 1)
            Align: =Align.Center
            Size: =12
            Visible: =varDataLoaded && CountRows(galSuppliers.AllItems) = 0
            X: =260
            Y: =300
            Width: =1070
            Height: =40

      - recSupFormDim:
          Control: Rectangle
          Properties:
            Fill: =RGBA(15, 32, 63, 0.55)
            X: =0
            Y: =0
            Width: =Parent.Width
            Height: =Parent.Height
            Visible: =varShowSupForm

      - recSupFormPanel:
          Control: Rectangle
          Properties:
            Fill: =Color.White
            X: =380
            Y: =50
            Width: =620
            Height: =650
            Visible: =varShowSupForm

      - lblSupFormTitle:
          Control: Label
          Properties:
            Text: =If(varSupEditMode, "Edit Supplier", "Add New Supplier")
            Color: =RGBA(23, 43, 77, 1)
            FontWeight: =FontWeight.Bold
            Size: =20
            X: =400
            Y: =65
            Width: =560
            Height: =40
            Visible: =varShowSupForm

      - lblSupFormIDCap:
          Control: Label
          Properties:
            Text: ="Supplier ID"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =120
            Width: =270
            Height: =22
            Visible: =varShowSupForm

      - lblSupFormID:
          Control: Label
          Properties:
            Text: =If(varSupEditMode, varSupEditID, varNewSupID)
            Color: =RGBA(23, 43, 77, 1)
            Fill: =RGBA(241, 245, 249, 1)
            FontWeight: =FontWeight.Semibold
            Size: =12
            X: =400
            Y: =144
            Width: =270
            Height: =38
            Visible: =varShowSupForm

      - lblSupFormStatusCap:
          Control: Label
          Properties:
            Text: ="Status"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =120
            Width: =260
            Height: =22
            Visible: =varShowSupForm

      - ddSupFormStatus:
          Control: Classic/DropDown
          Properties:
            Items: =Choices(Suppliers.SupplierStatus)
            Default: =If(varSupEditMode, varSupEditRec.SupplierStatus.Value, "Active")
            Size: =12
            X: =700
            Y: =144
            Width: =260
            Height: =38
            Visible: =varShowSupForm

      - lblSupFormNameCap:
          Control: Label
          Properties:
            Text: ="Supplier Name"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =196
            Width: =560
            Height: =22
            Visible: =varShowSupForm

      - txtSupFormTitle:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSupEditMode, varSupEditRec.Title, "")
            HintText: ="For example Shree Buildmart Supplies"
            Size: =12
            X: =400
            Y: =220
            Width: =560
            Height: =40
            Visible: =varShowSupForm

      - lblSupFormContactCap:
          Control: Label
          Properties:
            Text: ="Contact Person"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =274
            Width: =270
            Height: =22
            Visible: =varShowSupForm

      - txtSupFormContact:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSupEditMode, varSupEditRec.ContactPerson, "")
            Size: =12
            X: =400
            Y: =298
            Width: =270
            Height: =40
            Visible: =varShowSupForm

      - lblSupFormPhoneCap:
          Control: Label
          Properties:
            Text: ="Phone Number"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =274
            Width: =260
            Height: =22
            Visible: =varShowSupForm

      - txtSupFormPhone:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSupEditMode, varSupEditRec.PhoneNumber, "")
            HintText: ="+91 90000 00000"
            Size: =12
            X: =700
            Y: =298
            Width: =260
            Height: =40
            Visible: =varShowSupForm

      - lblSupFormEmailCap:
          Control: Label
          Properties:
            Text: ="Email"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =352
            Width: =270
            Height: =22
            Visible: =varShowSupForm

      - txtSupFormEmail:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSupEditMode, varSupEditRec.Email, "")
            HintText: ="name@company.com"
            Size: =12
            X: =400
            Y: =376
            Width: =270
            Height: =40
            Visible: =varShowSupForm

      - lblSupFormCityCap:
          Control: Label
          Properties:
            Text: ="City"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =700
            Y: =352
            Width: =260
            Height: =22
            Visible: =varShowSupForm

      - txtSupFormCity:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSupEditMode, varSupEditRec.City, "Vadodara")
            Size: =12
            X: =700
            Y: =376
            Width: =260
            Height: =40
            Visible: =varShowSupForm

      - lblSupFormAddressCap:
          Control: Label
          Properties:
            Text: ="Address"
            Color: =RGBA(100, 116, 139, 1)
            Size: =10
            X: =400
            Y: =430
            Width: =560
            Height: =22
            Visible: =varShowSupForm

      - txtSupFormAddress:
          Control: Classic/TextInput
          Properties:
            Default: =If(varSupEditMode, varSupEditRec.Address, "")
            Mode: =TextMode.MultiLine
            Size: =12
            X: =400
            Y: =454
            Width: =560
            Height: =80
            Visible: =varShowSupForm

      - lblSupFormNote:
          Control: Label
          Properties:
            Text: ="Suppliers are never deleted because purchase orders are linked to the Supplier ID. To stop using a supplier, change its status."
            Color: =RGBA(100, 116, 139, 1)
            Size: =9
            X: =400
            Y: =542
            Width: =560
            Height: =40
            Visible: =varShowSupForm

      - lblSupFormError:
          Control: Label
          Properties:
            Text: =varSupFormError
            Color: =RGBA(185, 28, 28, 1)
            FontWeight: =FontWeight.Semibold
            Size: =10
            X: =400
            Y: =588
            Width: =560
            Height: =30
            Visible: =varShowSupForm && !IsBlank(varSupFormError)

      - btnSupFormCancel:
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
            Visible: =varShowSupForm
            OnSelect: =Set(varShowSupForm, false)

      - btnSupFormSave:
          Control: Classic/Button
          Properties:
            Text: =If(varSupEditMode, "Save Changes", "Add Supplier")
            Fill: =RGBA(22, 163, 74, 1)
            HoverFill: =RGBA(21, 128, 61, 1)
            Color: =Color.White
            FontWeight: =FontWeight.Bold
            BorderThickness: =0
            X: =805
            Y: =638
            Width: =175
            Height: =42
            Visible: =varShowSupForm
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
