The Grid component is a data grid component that makes it easy to render information from different data sources in a table format. It contains high levels of built in-functionality that are managed by a simple configuration in just a few lines of code.

For example, take this nesting of linked grid components

<img width="1571" height="911" alt="image" src="https://github.com/user-attachments/assets/c983d128-59cb-4bb3-892a-0569c525876a" />


Which was created using the following lines of code

```csharp
@{
	var customerColumns = new List<GridColumn>
	{
		new GridColumn("customerid", "CustomerID") {PrimaryKey = true },
		new GridColumn("firstname", "Forename"),
		new GridColumn("lastname", "Surname"),
		new GridColumn("email", "Email Address") {Format = FormatType.Email },
		new GridColumn("address", "Address"),
		new GridColumn("city", "City") { InitialSortOrder = SortOrder.Desc},
		new GridColumn("postalcode", "Post Code"),
	};
	
	var invoiceColumns = new List<GridColumn>
	{
		new GridColumn("invoiceid", "Invoice ID") {PrimaryKey = true },
		new GridColumn("customerid", "Customer ID") {ForeignKey = true, DataOnly = true },
		new GridColumn("invoicedate", "Date") { DataType = typeof(DateTime)},
		new GridColumn("billingaddress", "Address"),
		new GridColumn("billingcity", "City"),
		new GridColumn("billingstate", "State"),
		new GridColumn("billingcountry", "Country"),
		new GridColumn("billingpostalcode", "Post Code"),
	};
	
	var invoiceItemColumns = new List<GridColumn>
	{
		new GridColumn("invoicelineid", "Invoice Line ID"),
		new GridColumn("invoiceid", "Invoice ID") {ForeignKey = true, DataOnly = true },
		new GridColumn("trackid", "Track") { Lookup = new Lookup("tracks","trackid", "name") },
		new GridColumn("unitprice", "Price") {Format = "c"},
		new GridColumn("quantity", "Qty"),
	};
	
	var invoiceLineGridModel = new GridModel("Invoice_items");
	invoiceLineGridModel.Columns = invoiceItemColumns;
	invoiceLineGridModel.Caption = "Invoice Lines";
	invoiceLineGridModel.ToolbarPosition = ToolbarPosition.Hidden;
	
	var invoiceGridModel = new GridModel("Invoices");
	invoiceGridModel.Columns = invoiceColumns;
	invoiceGridModel.NestedGrid = invoiceLineGridModel;
	invoiceGridModel.Caption = "Invoices";
	invoiceLineGridModel.ToolbarPosition = ToolbarPosition.Hidden;
	
	var customerGridModel = new GridModel(DataSourceType.SQLite, "Chinook", "Customers");
	customerGridModel.Columns = customerColumns;
	customerGridModel.NestedGrid = invoiceGridModel;
	
	@(await new DbNetSuiteCore.GridControl(HttpContext).Render(customer[GridModel](https://github.com/v1/docs/constructors)))
}
```
Creating Grid components requires the configuration of 2 types of object, the GridModel and the [GridColumn](https://github.com/v1/docs/constructors-1)