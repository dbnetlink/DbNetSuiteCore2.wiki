# Overview 
The Grid component is a data grid component that makes it easy to render information from different data sources in a table format. It contains high levels of built in-functionality that are managed by a simple configuration in just a few lines of code.

For example, take this nesting of linked grid components

<img alt="image" src="https://github.com/user-attachments/assets/c983d128-59cb-4bb3-892a-0569c525876a" />


Which was created using the following lines of code

```c#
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

# Grid Model
## Constructor
The constructors for the GridModel object pass in the minimal information required in order to be able to render a grid control and differ slightly based on the data source being used.

They can be grouped by the type of data source used as follows:

* Relational Database
* Excel/JSON
* MongoDB
* File System

#### Relational Database (MSSQL, PostgreSQL, MySQL and SQLite)
For relational databases (MSSQLServer, PostgreSQL, MySQL and SQLite) the constructor always has the following 3 arguments (or 4 if passing parameters to a stored procedure)

dataSourceType (DataSourceType enum) - The type of database (MSSQLServer, PostgreSQL, MySQL and SQLite)

connectionAlias (string) - The connection alias or full connection string for the database

tableName (string) - The table,view or stored procedure name. Mutiple tables/views can be specified along with join information.

For stored procedures there is an optional 4th parameters where the parameters stored procedure is supplied.

parameters (List) - A list of named parameters with values expected by the stored procedure. If the stored procedure does not have any parameters an empty list should be supplied.

See below for examples of constructors

```c#
...
var employeeGrid = new GridModel(DataSourceType.SQLite, "Chinook", "Employees");
...
var ordersGrid = new GridModel(DataSourceType.PostgreSql, "Sakila", "salesorder");
...
var customerGridModel = new GridModel(DataSourceType.PostgreSql, "Sakila", "Customer join Address on Customer.Address_Id == Address.Address_Id join City on City.City_Id = Address.City_Id");
...
var ordersGridParameters = new List<DbParameter>() { new DbParameter("orderDate", new DateTime(2006, 5, 1)) };
var ordersGrid = new GridModel(DataSourceType.MySql, "Northwind", "GetOrdersBeforeDate", ordersGridParameters);
...
```
#### Excel and JSON
For for file or url data sources (Excel or JSON) the constructor always has the following 2 arguments:

dataSourceType (DataSourceType enum) - The type of file (Excel or JSON)

filePath (string) - The file name or url of the data source

For Excel there is an optional 3rd parameters where the name of the worksheet can be supplied

sheetName (string) - The name of the specific worksheet where the workbook contains multiple sheets and you want to select a specific one by name

See below for examples of file/url constructors are below
```c#
...
var superstoreGrid = new GridModel(DataSourceType.Excel, "/data/excel/superstore.csv");
...
var superstoreGrid = new GridModel(DataSourceType.Excel, "/data/excel/stats.xlsx", "sheet5");
...
var superstoreGrid = new GridModel(DataSourceType.Excel, "c:\\users\\username\\documents\\superstore.xlsx");
...
var employeesGrid = new GridModel(DataSourceType.JSON, "/data/json/employees.json");
...
var employeesGrid = new GridModel(DataSourceType.JSON, "c:\\users\\username\\documents\\employees.json");
...
var employeesGrid = new GridModel(DataSourceType.JSON, "https://myapi.com/getemployees");
...
```
For the Excel data source type the file extension can be xlsx, xls or csv. The path to the file can be either relative (to the root of the web site) or absolute (file system) or in the case of a JSON file an absoute URL. For JSON data sources the url can point to to a JSON file or an end-point that serves JSON

JSON can also be provided as a string as in the example below. This gives the opporuntity to modify or transform a raw JSON data source before passing it to the grid control. e.g.
```c#
...
HttpClient client = new HttpClient();
string json = await client.GetStringAsync("https://api.nobelprize.org/v1/prize.json");
NobelPrizes nobelPrizes = System.Text.Json.JsonSerializer.Deserialize(json);
List<NobelPrizeLaureate> transformedList = nobelPrizes.prizes.Where(p => p.laureates != null).SelectMany(p => p.laureates.Select(l => new { p, l })).Select(x => new NobelPrizeLaureate(x.p, x.l)).ToList();
var gridModel = new GridModel(DataSourceType.JSON, System.Text.Json.JsonSerializer.Serialize(transformedList));
...
```

#### MongoDB
The constructor for MongoDB is similar to that for relational databases except that the database name must be suppled as an additional property

dataSourceType (DataSourceType enum) - MongoDB

connectionAlias (string) - The connection to the MongoDB server (either as a connection alias or the full url)

tableName (string) - The name of the MongoDB database collection

In addition the name of the MongoDB database must be supplied in the additional DatabaseName property.

```c#
...
var moviesGrid = new GridModel(DataSourceType.MongoDB, "MongoDb(remote)", "movies") { DatabaseName = "sample_mflix" };
...
var ordersGrid = new GridModel(DataSourceType.MongoDB, "mongodb://localhost:27017/", "Orders") { DatabaseName = "Northwind" };
...
```
#### File System
The constructor when using the File system as a data source require the data source type and the path to the root folder

dataSourceType (DataSourceType enum) - FileSystem

url (string) - The path to root folder (relative or absolute)

```c#
...
var pagesGrid = new GridModel(DataSourceType.FileSystem, "../Pages");
...
var imagesGrid = new GridModel(DataSourceType.FileSystem, "C:\\Users\\username\\documents\\images") ;
...
```
## Properties
### Cache (bool)
If set to true it will cache the data source in memory to improve performance. Only applies to the JSON data source type
```c#
...
ordersGrid.Cache = true;
...
```
### Caption (string)
Add a caption (title) to the grid control
```c#
...
customerGrid.Caption = "Northwind Customers";
...
```


### ClientEvents (Dictionary<GridClientEvent, string>)
Assigns the name of client-side method invoked in response to the type of event specified. Details of the different types of event can be found here
```c#
...
invoiceGrid.ClientEvents[GridClientEvent.CellTransform] = "highlightQuantity";
...
```
```js
<script>
    function highlightQuantity(gridControl, args) {
        switch (args.columnName.toLowerCase()) {
            case "ProductName":
                break;
            default:
                var qty = Number(args.cell.dataset.value)
                if (qty > 100) {
                    args.cell.style='background-color:salmon'
                }
                break;
        }
    }
</script>
```
Client-side events are covered more fully in the Events and Client-side API sections

### Columns (IEnumerable<GridColumn>)
The Columns property allows you to define the list columns to be selected from the table(s)/view(s). Each column is defined using the GridColumn object which allows additional properties to be associated with the column.
```c#
...
var productsGrid = new GridModel(DataSourceType.SQLite, "Northwind(sqlite)", "Products") { ViewDialog =  new ViewDialog() { LayoutColumns = 2 } };
productsGrid.Columns = new List<GridColumn>() {
	new GridColumn("ProductID") { PrimaryKey = true },
	new GridColumn("ProductName"),
	new GridColumn("SupplierID","Supplier") { Lookup = new Lookup("Suppliers", "SupplierId", "CompanyName"), Filter = true },
	new GridColumn("CategoryID","Category") { Lookup = new Lookup("Categories", "CategoryID", "CategoryName"), Filter = true },
	new GridColumn("QuantityPerUnit", "Qty."),
	new GridColumn("UnitPrice","Price") { Format = "c"},
	new GridColumn("UnitsInStock", "Stock"),
	new GridColumn("UnitsOnOrder","On Order"),
	new GridColumn("ReorderLevel"),
	new GridColumn("Discontinued") { DataType = typeof(Boolean)}
};
...
```
### DatabaseName (string)
Specifies the name of the MongoDB database. MongoDB only.

var moviesGrid = new GridModel(DataSourceType.MongoDB, "MongoDb(remote)", "movies") { DatabaseName = "sample_mflix" };
### DeferredLoad (bool)
When set to true the grid will only be loaded when it becomes visible. For example, if you have have a tabbed interface with a grid control shown on each tab then the grid will only load when the tabe is selected. This can be helpful in reducing the load on the server in some situations.

```razor
<div class="tab-content" id="tabContent">
    @foreach (string tab in ratings)
    {
        var filmsModel = new GridModel(DataSourceType.SQLite, "Sakila(sqlite)", "Film join Language on Film.Language_id = language.language_id")
        {
            Columns = ColumnInfoHelper.FilmGridColumns(),
            FixedFilter = "rating = @rating",
            FixedFilterParameters = new List<DbParameter>() { new DbParameter("@rating", tab) },
            ViewDialog = new ViewDialog()
        };
        filmsModel.DeferredLoad = true;
        <div class="tab-pane fade @(tab == ratings.First() ?"show active" : string.Empty)" id="@(tab)-pane" role="tabpanel" aria-labelledby="@(tab)-tab">
            @(await new DbNetSuiteCore.GridControl(HttpContext).Render(filmsModel))
        </div>
    }
</div>
```
### FixedFilter (string)
Defines a filter that restricts the rows returned to the grid. All searching and filtering done in grid is in the context of this filter. For RDBMS data sources the property can used in conjunction with the FixedFilterParameters property which makes it easier to use non-string data types such as dates in the filter
```c#
var gridModel = new GridModel(DataSourceType.FileSystem, "/data/excel") { FixedFilter = "(IsDirectory = 1 or Extension in ('xlsx','xls','csv'))" };
```
For MongoDB the filter must be expressed in the form of JSON that can be deserialized into a BsonDocument
```c#
...
customersGrid.FixedFilter = "{\"Country\": {\"$eq\": \"USA\"}}"; // Country = 'USA'
...
customersSelect.FixedFilter = "{\"CompanyName\": {\"$regex\": \"^b\", \"$options\": \"i\"}}"; // Company name starts with 'b'
...
```
### FixedFilterParameters (List<DbParameter>)
Used in conjunction with the FixedFilter property to supply a parameterised filter which makes it easier to define filter values such as dates
```c#
...
invoiceGrid.FixedFilter = "InvoiceDate >= @EarliestDate";
invoiceGrid.FixedFilterParameters = new List<DbParameter>() { new DbParameter("@EarliestDate", DateTime.Today.AddDays(-60))};
...
```
FixedFilterParameters is only supported for the MSSQL, MySql, PostgreSql and SQLite data source types.

### HeadingMode (HeadingMode)
To hide the headings set the HeadingMode to Hidden. If you have a grid with a lot of rows you can set the HeadingMode to Frozen which will pin the headings to the top of the browser window as you scroll through the rows
```c#
...
invoiceGrid.HeadingMode = HeadingMode.Frozen;
...
leagueGrid.HeadingMode = HeadingMode.Hidden;
...
```
### IncludeJsonData (bool)
Includes a representation of the grid data in JSON format. This is typically used when you want to integrate the grid data with a 3rd party JS library such as charting.
```c#
...
categoryChartGrid.IncludeJsonData = true;
categoryChartGrid.ToolbarPosition = ToolbarPosition.Hidden;
categoryChartGrid.Bind(GridClientEvent.PageLoaded, "renderChart");
...
```
```js
 <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

 <script>
     let salesChart = null;

     function renderChart(gridControl, args)
     {
          if (salesChart)
          {
              salesChart.data.labels = gridControl.columnSeriesData("CategoryName");
              salesChart.data.datasets[0].data = gridControl.columnSeriesData("ProductSales");
              salesChart.update();
          }
          else
          {
              const ctx = document.getElementById('salesByCategory');
              salesChart = new Chart(ctx, {
                type: 'bar',
                data: {
                  labels: gridControl.columnSeriesData("CategoryName"),
                  datasets: [{
                    label: 'Sales By Category',
                     data: gridControl.columnSeriesData("ProductSales")
                  }]
                }
              });
          }
     }
 </script>
```
### LinkedControl (ComponentModel)
The LinkedControl property allows a child control (grid or form) to be assigned to a parent grid. The parent grid must define a column as a PrimaryKey and the child control must define the column to be matched against as a ForeignKey
```c#
var invoiceLineGrid = new GridModel("Invoice_items");
invoiceLineGrid.Columns = new List<GridColumn>
{
    new GridColumn("invoicelineid", "Invoice Line ID"),
    new GridColumn("invoiceid", "Invoice ID") {ForeignKey = true },
    ...
};

var invoiceGrid = new GridModel("Invoices");
invoiceGrid.Columns = new List<GridColumn>
{
    new GridColumn("invoiceid", "Invoice ID") {PrimaryKey = true },
    new GridColumn("customerid", "Customer ID") {ForeignKey = true },
    ...
};
invoiceGrid.LinkedControl = invoiceLineGrid;

var customerGrid = new GridModel(DataSourceType.SQLite, "Chinook(sqlite)", "Customers");
customerGrid.Columns = new List<GridColumn>
{
    new GridColumn("customerid", "CustomerID") {PrimaryKey = true },
    ...
};
customerGrid.LinkedControl = invoiceGrid;

@(await new DbNetSuiteCore.GridControl(HttpContext).Render(customerGrid))
@(await new DbNetSuiteCore.GridControl(HttpContext).Render(invoiceGrid))
@(await new DbNetSuiteCore.GridControl(HttpContext).Render(invoiceLineGrid))
```
Note that the constructor for the child grid models only require the table/view name as an argument as the DataSourceType and ConnectionAlias properties are inherited from the parent model.

It is possible to assign more than one child grid to a parent grid

```c#
 var actorsGrid = new GridModel(DataSourceType.SQLite, "Sakila(sqlite)", "film_actor")
 {
     Columns = new List<GridColumn>()
     {
         new GridColumn("film_id") {ForeignKey = true},
         new GridColumn("actor_id","Actor") {Lookup = new Lookup("actor","actor_id","last_name")}
     }
 };

 var categoryGrid = new GridModel(DataSourceType.SQLite, "Sakila(sqlite)", "film_category")
 {
     Columns = new List<GridColumn>()
     {
         new GridColumn("film_id") {ForeignKey = true},
         new GridColumn("category_id","Category") {Lookup = new Lookup("category","category_id","name")}
     }
 };

 var filmGrid = new GridModel(DataSourceType.SQLite, "Sakila(sqlite)", "Film join Language on Film.Language_id = language.language_id")
 {
     Columns = new List<GridColumn>()
     {
         new GridColumn("film.film_id", "FilmID") { PrimaryKey = true},
         new GridColumn("film.title", "Title"),
         new GridColumn("film.description", "Description"),
         ...
     }
 };

 filmGrid.LinkedControl = actorsGrid;
 filmGrid.LinkedControl = categoryGrid;
```
### MultiRowSelectLocation (MultiRowSelectLocation)
Used in conjunction with RowSelection when set to Multiple

### NestedGrid (GridModel)
Assiging a grid model to the NestedGrid property will make that grid a child of the grid. A parent grid must define a column as a PrimaryKey and a nested child grid must defined a column as a ForeignKey. Nesting can have as many levels as necessary.
```c#
var invoiceLineGrid = new GridModel("Invoice_items");
invoiceLineGrid.Columns = new List<GridColumn>
{
    new GridColumn("invoicelineid", "Invoice Line ID"),
    new GridColumn("invoiceid", "Invoice ID") {ForeignKey = true },
    ...
};

var invoiceGrid = new GridModel("Invoices");
invoiceGrid.Columns = new List<GridColumn>
{
    new GridColumn("invoiceid", "Invoice ID") {PrimaryKey = true },
    new GridColumn("customerid", "Customer ID") {ForeignKey = true },
    ...
};
invoiceGrid.NestedGrid = invoiceLineGrid;

var customerGrid = new GridModel(DataSourceType.SQLite, "Chinook(sqlite)", "Customers");
customerGrid.Columns = new List<GridColumn>
{
    new GridColumn("customerid", "CustomerID") {PrimaryKey = true },
    ...
};
customerGrid.NestedGrid = invoiceGrid;

@(await new DbNetSuiteCore.GridControl(HttpContext).Render(customerGrid))
```

Note the Render method is only called on the top level parent grid as child nested grids are rendered inside their parent. Note that is possible to have multiple nested grids for a single parent.
```c#
...
filmGrid.NestedGrid = actorsGrid;
filmGrid.NestedGrid = categoryGrid;
...
```
### OptimizeForLargeDataset (Boolean)
Set this property to true if you want to browse very large datasets (more than 10,000 rows) as this will perform pagination at the database level which will make the grid control much faster and reduce memory consumption on the server.
```c#
...
messageLogGrid.OptimizeForLargeDataset = true;
...
```
### QueryLimit (Int32)
Limits the number of rows return by the grid control. If the limit is reached a message is displayed in the toolbar
```c#
...
moviesGrid.QueryLimit = 200;
...
```


### RowSelection (RowSelection)
Defines the behaviour of row selection. There are 3 options.

* Single - Only single row can be selected an at any one time (default)
* Multiple - Multiple rows can be selected
* None - Row selection is disabled
```c#
...
invoiceGrid.RowSelection = RowSelection.Multiple;
...
```
### Search (bool)
Controls the availability of the Search Dialog button in the toolbar. Set to true by default. The columns that appear in the search dialog are controlled by the grid column Search property.
```c#
...
invoiceLineGridModel.Search = true;
...
```
### ToolbarPosition (ToolbarPosition)
Specifies the position or absence of the Grid toolbar. Default is Top
```c#
...
invoiceLineGridModel.ToolbarPosition = ToolbarPosition.Hidden;
...
```
Note that when the toolbar us Hidden then all the selected rows will be displayed as a single page

### ViewDialog (ViewDialog)
The ViewDialog model is used to configure the View Dialog that can be used to display more detailed information about a selected row in a grid.
```c#
...
employeeGrid.ViewDialog = new ViewDialog() { MaxWidth = 300, MaxHeight = 400, LayoutColumns = 2 };
...
```
The ViewDialog model has the following properties:

* LayoutColumns - The number of columns over which the view dialog will distribute the grid columns
* MaxHeight - The maximum height of the dialog in pixels. If the height is exceeded then scrollbars will be added
* MaxWidth- The maximum width of the dialog in pixels. If the width is exceeded then scrollbars will be added

## Methods
### Bind (GridClientEvent [eventType](https://github.com/v1/docs/gridmodel-enums#GridClientEvent), string methodName)
The Bind method allows a client-side event to be linked to a JavaScript method using the name of that method

```c#
...
productsGrid.Bind(GridClientEvent.RowTransform, "highlightGridLowStock");
productsGrid.Bind(GridClientEvent.ViewDialogUpdated, "highlightViewLowStock");
...
```

```js
...
function highlightGridLowStock(gridControl, args) {
    highlightLowStock(gridControl, args.row);
    highlightDiscontinued(gridControl, args.row);
}

function highlightViewLowStock(gridControl, args) {
    highlightLowStock(args.viewDialog)
}

function highlightLowStock(control, row) {
	var unitsInStock = parseInt(control.columnValue("UnitsInStock", row));
	var reorderLevel = parseInt(control.columnValue("ReorderLevel", row));

	if (unitsInStock < reorderLevel) {
		if (row) {
			row.style.fontWeight = "bold";
		}
		let unitsInStockCell = control.columnCell("UnitsInStock", row);
		let reorderLevelCell = control.columnCell("ReorderLevel", row);

		unitsInStockCell.style.backgroundColor = "#CD6155"
		unitsInStockCell.style.color = "#F2D7D5";

		reorderLevelCell.style.backgroundColor = "#CD6155"
		reorderLevelCell.style.color = "#F2D7D5";
	}
}

function highlightDiscontinued(gridControl, row) {

	if (gridControl.columnValue("Discontinued", row) == "Active") {
		return
	}

	console.log(gridControl.columnValue("Discontinued", row))

	row.style.backgroundColor = "whitesmoke";
	row.style.color = "gainsboro";
}
...
```
## Enums
### AggregateType
Defines the type of Aggregate associated with a [GridColumn](https://github.com/v1/docs/properties-1)

* None
* Sum
* Avg
* Min
* Max
* Count
```c#
...
new GridColumn("ProductName", "Product"),
new GridColumn("UnitPrice", "Unit Price") {Format = "c", Aggregate = AggregateType.Sum},
new GridColumn("Quantity", "Qty") {Aggregate = AggregateType.Sum},
new GridColumn("(UnitPrice*Quantity)", "Price") {Format = "c", Aggregate = AggregateType.Sum},
...
```
### DataSourceType
Defines the type of data source used for the control

* SQLite
* MSSQL
* JSON
* FileSystem
* MySql
* PostgreSql
* Oracle
* Excel
* MongoDB
```c#
...
var employeeGrid = new GridModel(DataSourceType.MSSQL, "AdventureWorks", "HumanResources.Employee");
...
var employeeGrid = new GridModel(DataSourceType.PostgreSql, "Chinook", "Employees");
...
var superstoreGrid = new GridModel(DataSourceType.Excel, "/data/excel/stats.xlsx", "sheet5");
...
var designImagesGrid = new GridModel(DataSourceType.FileSystem, "/Images/Products/Designs");
...
var ordersGrid = new GridModel(DataSourceType.MongoDB, "mongodb://localhost:27017/", "Orders") { DatabaseName = "Northwind" };
...
```
### FileSystemColumn
Used to define the columns used with the FileSystem data source type

* Icon
* Name
* LastModified
* IsDirectory
* Length
* Extension
* Content
* Folder
* Path
```c#
...
var samplesGrid = new GridModel(DataSourceType.FileSystem, "../Pages") { FixedFilter = "(IsDirectory = 1 or Name like '%.cshtml') and Name not in ('Shared','_ViewStart.cshtml','index.cshtml')" };
samplesGrid.Columns = new List<GridColumn>()
{
    new GridColumn(FileSystemColumn.Name.ToString()),
    new GridColumn(FileSystemColumn.Content.ToString(), "Summary") { RegularExpression = "<p data-summary>(.*?)</p>"}
}; 
...
```
### FilterType
Defines the type of Aggregate associated with a Filter

* None
* Default
* Distinct
```c#
...
new GridColumn("Country") { Filter = FilterType.Distinct},
...
new GridColumn("SupplierID","Supplier") { Lookup = new Lookup("Suppliers", "SupplierId", "CompanyName"), Filter = FilterType.Default },
new GridColumn("CategoryID","Category") { Lookup = new Lookup("Categories", "CategoryID", "CategoryName"), Filter = FilterType.Default },
...
```
### GridClientEvent
Defines the type of client-side event when linking client-side methods to grid events.

* Initialised
* PageLoaded
* RowSelected
* CellTransform
* RowTransform
* SelectedRowsUpdated
* ViewDialogUpdated
* FileDownload
```c#
...
gridModel.ClientEvents[GridClientEvent.CellTransform] = "createLink";
...
gridModel.ClientEvents[GridClientEvent.FileDownload] = "setFileName";
...
```
### HeadingMode
Defines the display and behaviour of Headings

* Normal
* Frozen
* Hidden
```c#
...
invoiceGrid.HeadingMode = HeadingMode.Frozen;
...
```
### MultiRowSelectLocation
Defines the side of the grid on which the multiple row selection checkboxes are rendered

* None
* Left
* Right
```c#
...
invoiceGrid.MultiRowSelectLocation = MultiRowSelectLocation.Right;
...
```
### RowSelection
Controls the behaviour of the RowSelection property

* Single
* Multiple
* None
```c#
...
invoiceGrid.RowSelection = RowSelection.Multiple;
invoiceGrid.MultiRowSelectLocation = MultiRowSelectLocation.Right;
invoiceGrid.ClientEvents[GridClientEvent.SelectedRowsUpdated] = "showSelectedRows";
...
```
### SortOrder
Defines the sort order

* Asc
* Desc
```c#
...
new GridColumn("city", "City") {InitialSortOrder = SortOrder.Desc },
...
```
### ToolbarPosition
Defines the location of the control toolbar

* Top
* Bottom
* Hidden

# Grid Column
The GridColumn model defines properties for each column of the GridModel
## Constructor

The constructors for the GridColumn object pass in the minimal information required in order to be able to render a grid control.

The first form of the constructor can be invoked with a single argument which is the name of the column.
```c#
...
new GridColumn("customer_id")
...
// If more than one table/view is selected and the same column name appears more than once it can be qualified by prefixing with the table/view name
new GridColumn("customer.customer_id")
...
// If a column name contains a space it should be delimited by using the appropriate database delimiter characters
new GridColumn("[Customer ID]"),
...
// Columns can also be combined using the syntax appropriate for the database
new GridColumn("coalesce(Address,'') || ', ' || coalesce(City,'')"),
...
// For MongoDB only you can use the dot notation to navigate the JSON heirarchy 
new GridColumn("tomatoes.viewer.rating")
...
// For the FileSystem data source use the only you can use the FileSystemColumn enum for a pre-defined list of column names 
new GridColumn(FileSystemColumn.Name.ToString())
...
```
When supplying the column name only the control generate a heading label based on the column name. If you want to specify the column table you can pass it as the second argument to the constructor
```c#
...
new GridColumn("customer_id", "Customer No.")
...
new GridColumn("coalesce(Address,'') || ', ' || coalesce(City,'')", "Address"),
...
new GridColumn("(UnitPrice*Quantity)", "Price")
...
```
If you want hide the database column name from inspection of the client-side code you can supply a column name alias as a 3rd argument by which you can reference the column in any client-side scripting events
```c#
...
new GridColumn("customer_id", "Customer No.", "CustID")
...
new GridColumn("ProductName", "Name", "ProdName")
...
```