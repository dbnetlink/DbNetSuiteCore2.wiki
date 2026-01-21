## Constructor
The constructors for the **GridModel** object pass in the minimal information required in order to be able to render a grid control and differ slightly based on the data source being used.

They can be grouped by the type of data source used as follows:

* Relational Database
* Excel/JSON
* MongoDB
* File System

#### Relational Database 
For relational databases (MSSQLServer, PostgreSQL, MySQL, Oracle and SQLite) the constructor always has the following 3 arguments (or 4 if passing parameters to a stored procedure)

* dataSourceType ([DataSourceType](grid-model#datasourcetype)) - The type of database (MSSQLServer, PostgreSQL, MySQL and SQLite)
* connectionAlias (string) - The connection alias or full connection string for the database
* tableName (string) - The table, view or stored procedure name. Mutiple tables/views can be specified along with join information.

For stored procedures there is an optional 4th parameters where the parameters stored procedure is supplied.

* parameters (List<[DbParameter](models#dbparameter)>) - A list of named parameters with values expected by the stored procedure. If the stored procedure does not have any parameters an empty list should be supplied.

See below for examples of constructors

```c#
...
var employeeGrid = new GridModel(DataSourceType.SQLite, "Chinook", "Employees");
...
var ordersGrid = new GridModel(DataSourceType.PostgreSql, "Sakila", "salesorder");
...
var customerGridModel = new GridModel(DataSourceType.PostgreSql, "Sakila", "Customer join Address on Customer.Address_Id == Address.Address_Id join City on City.City_Id = Address.City_Id");
...
var storedProcedureParams = new List<DbParameter>() { new DbParameter("orderDate", new DateTime(2006, 5, 1)) };
var ordersGrid = new GridModel(DataSourceType.MySql, "Northwind", "GetOrdersBeforeDate", storedProcedureParams);
...
```
#### Excel and JSON
For for file or url data sources (Excel or JSON) the constructor always has the following 2 arguments:

* dataSourceType ([DataSourceType](grid-model#datasourcetype)) - The type of file (Excel or JSON)
* filePath (string) - The file name or url of the data source

For Excel there is an optional 3rd parameters where the name of the worksheet can be supplied

* sheetName (string) - The name of the specific worksheet where the workbook contains multiple sheets and you want to select a specific one by name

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
var bathingWatersGrid = new GridModel(DataSourceType.Excel, "https://assets.publishing.service.gov.uk/media/69205a9da0e0fb4c2936ab72/EMBARGOED_EA_National_Bathing_Waters_Classification_Results_2025.ods", "Class_Results");

...
```
For the Excel data source type the file extension can be xlsx, xls, ods (Open Document Spreadheet) or csv. The path to the file can be either relative (to the root of the web site) or absolute (file system) or in the case of a JSON file an absoute URL. For JSON data sources the url can point to to a JSON file or an end-point that serves JSON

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

* dataSourceType ([DataSourceType](grid-model#datasourcetype)) - MongoDB
* connectionAlias (string) - The connection to the MongoDB server (either as a connection alias or the full url)
* tableName (string) - The name of the MongoDB database collection

In addition the name of the MongoDB database must be supplied in the additional [DatabaseName](#DatabaseName-string) property.

```c#
...
var moviesGrid = new GridModel(DataSourceType.MongoDB, "MongoDb(remote)", "movies") { DatabaseName = "sample_mflix" };
...
var ordersGrid = new GridModel(DataSourceType.MongoDB, "mongodb://localhost:27017/", "Orders") { DatabaseName = "Northwind" };
...
```
#### File System
The constructor when using the File system as a data source require the data source type and the path to the root folder

* dataSourceType ([DataSourceType](grid-model#datasourcetype)) - FileSystem
* url (string) - The path to root folder (relative or absolute)

```c#
...
var pagesGrid = new GridModel(DataSourceType.FileSystem, "../Pages");
...
var imagesGrid = new GridModel(DataSourceType.FileSystem, "C:\\Users\\username\\documents\\images") ;
...
```
## Properties
### ApiRequestHeaders (Dictionary<string,string>)
The **ApiRequestHeaders** property allows a request header value to be passed to a JSON API call. Only applies to the JSON data source type.
```c#
...
var latitude = HttpContext.Request.Query["latitude"];
var longitude = HttpContext.Request.Query["longitude"];
var gridModel = new GridModel(DataSourceType.JSON, $"https://api.ratings.food.gov.uk/Establishments?longitude={longitude}&latitude={latitude}&maxDistanceLimit=10");
gridModel.ApiRequestHeaders["x-api-version"] = "2";
...
```
### ApiRequestParameters (Dictionary<string,string>)
The **ApiRequestParameters** property allows a request parameter value to be passed to a JSON API call. Only applies to the JSON data source type. The difference between putting the parameters directly into the Url in the [constructor](#Excel-and-JSON) and supplying then via the **ApiRequestParameters** is that they can be updated using the client-side API to refresh the grid data.
```c#
...
var gridModel = new GridModel(DataSourceType.JSON, $"https://api.ratings.food.gov.uk/Establishments");

gridModel.Caption = ViewData["title"].ToString();
gridModel.ApiRequestHeaders["x-api-version"] = "2";
gridModel.ApiRequestParameters["name"] = "xxxxxxxxx";
gridModel.ApiRequestParameters["latitude"] = "";
gridModel.ApiRequestParameters["longitude"] = "";
gridModel.ApiRequestParameters["maxDistanceLimit"] = "";
gridModel.ApiRequestParameters["businessTypeId"] = "";
gridModel.ClientEvents[GridClientEvent.Initialised] = "saveGridRef";
...
```
```js
<script>
function updateParams(longitude,latitude)
{
    var params = {}
    params.latitude = latitude;
    params.longitude = longitude;
    params.name = '';
    window.foodRatingsGrid.updateApiRequestParameters(params);
}

function saveGridRef(sender, args)
{
    window.foodRatingsGrid = sender;
}
</script>
```
### Cache (bool)
If set to true it will cache the data source in memory to improve performance. Only applies to the JSON and Excel data source types. By default data will only be cached for the instance of a grid for that user. If you want to cache data across all the instances of the grid across users then specify a value for the [CacheKey](#cachekey_string)
```c#
...
ordersGrid.Cache = true;
...
```
### CacheKey (string)
Setting the **CacheKey** property to a unique value will allow the cached instance of the grid data to be available to all users of the grid control.
```c#
...
var gridModel = new GridModel(DataSourceType.Excel, "http://ccgbcodni-cbcni.opendata.arcgis.com/datasets/42b6ad70a304442dbdb963974d44b433_0.csv") 
{
    CacheKey = "dd2ce447-589c-45aa-be9f-0b600b6466e4" 
};
...
```
### Caption (string)
Add a caption (title) to the grid control
```c#
...
customerGrid.Caption = "Northwind Customers";
...
```


### ClientEvents (Dictionary<[GridClientEvent](grid-model#gridclientevent), string>)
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

### Columns (IEnumerable<[GridColumn](grid-column)>)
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
### Copy(bool)
Show/hide the copy to clipboard button in the toolbar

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

### CustomisationPlugin (Type)
Allows a [Plugin](plugins) class that implements the [ICustomisationPlugin](plugins#ICustomisationPlugin) interface to be associated with grid control via its Type. At runtime the class is created and can alter the behaviour of the control by implementing any of the methods defined in the interface.

### Export(bool)
Show/hide the export button and format options in the toolbar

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
### FixedFilterParameters (List<[DbParameter](models#dbparameter)>)
Used in conjunction with the FixedFilter property to supply a parameterised filter which makes it easier to define filter values such as dates
```c#
...
invoiceGrid.FixedFilter = "InvoiceDate >= @EarliestDate";
invoiceGrid.FixedFilterParameters = new List<DbParameter>() { new DbParameter("@EarliestDate", DateTime.Today.AddDays(-60))};
...
```
FixedFilterParameters is only supported for the MSSQL, MySql, PostgreSql and SQLite data source types.

### HeadingMode ([HeadingMode](#headingmode))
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

### JsonArrayProperty (string)
When using JSON as a data source the assumption the whole data source is a JSON Array ([]). If however the array required for the data source is a property of the JSON then you can specify the name of the property in **JsonArrayProperty**

```c#
...
countriesGrid.JsonArrayProperty = "countries";
...
```
```json
{
    "countries": [
    {
	"id": 1,
	"name": "England",
	"nameKey": "England",
	"code": "ENG"
    },
    ...
}
```

### JsonTransformPlugin (Type)
Allows a [Plugin](plugins) class that implements the [IJsonTransformPlugin](plugins#IJsonTransformPlugin) interface to be associated with grid control via its Type. At runtime the class is created and the code in the *Transform* method applied to the de-serialized JSON to create a new IEnumerable that is then used as the data source for the grid.

### LinkedControl (ComponentModel)
The LinkedControl property allows a child control (grid or form) to be assigned to a parent grid. The parent grid must define a column as a PrimaryKey and the child control must define the column to be matched against as a ForeignKey
```razor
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
### MultiRowSelectLocation ([MultiRowSelectLocation](#multirowselectlocation))
Used in conjunction with RowSelection when set to Multiple

### NestedGrid ([GridModel](grid-model))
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
Set this property to true if you want to browse large datasets (more than 10,000 rows) as this will perform pagination at the database level which will make the grid control much faster and reduce memory consumption on the server.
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


### RowSelection ([RowSelection](#rowselection))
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
### SheetName (string)
When using a spreadsheet as a data source the first sheet will be used by default. If the spreadsheet contains multiple sheets you can specify the name of the sheet you can to use with this property.
### ToolbarPosition ([ToolbarPosition](#ToolbarPosition))
Specifies the position or absence of the Grid toolbar. Default is Top
```c#
...
invoiceLineGridModel.ToolbarPosition = ToolbarPosition.Hidden;
...
```
Note that when the toolbar us Hidden then all the selected rows will be displayed as a single page

### ViewDialog ([ViewDialog](models#viewdialog))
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
### Bind ([GridClientEvent](#GridClientEvent) eventType, string methodName)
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
## Events
Events are a way in which you can interact with the grid control [client-side API](grid-client-api) and allows you to react to certain client-side events raised by the control using JavaScript

```c#
...
invoiceGrid.ClientEvents[GridClientEvent.SelectedRowsUpdated] = "showSelectedRows";
...
```
```js
<script>
    function showSelectedRows(gridControl, args) {
        alert(`The following values are currently selected => ${args.selectedValues}`)
    }
</script>
```
Invoked methods are passed a reference to the client-side grid object from which the client-side API can be accessed and a second parameter that has different properties depending on the event.

The following events are available

### Initialised
This event is fired once after the grid page first loads.

### PageLoaded
This event is fired every time a grid page is loaded.

### RowSelected
This event is invoked every time a grid row is selected. The second argument passed to the method has the following properties:

* selectedRow - Reference to the selected <tr/> element

### CellTransform
This event is invoked for each cell in the grid page just after it has been loaded and gives an opportunity to customise the contents or styling of the cell. The second argument passed to the method has the following properties:

* cell - Reference to the table <td/> element
* columnName - Name of the column associated with the cell
```c#
...
invoiceGrid.ClientEvents[GridClientEvent.CellTransform] = "highlightQuantity";
...
```
```js
<script>
function highlightQuantity(gridControl, args) {
    switch (args.columnName.toLowerCase()) {
        case "productname":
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
### RowTransform
This event is invoked for each row in the grid page just after it has been loaded and gives an opportunity to customise the contents or styling of the row. The second argument passed to the method has the following properties:

* row - Reference to the table <tr/> element
```c#
...
productsGrid.Bind(GridClientEvent.RowTransform, "highlightGridLowStock");
productsGrid.Bind(GridClientEvent.ViewDialogUpdated, "highlightViewLowStock");
...
```
```js
<script>
	function highlightGridLowStock(gridControl, args) {
		highlightLowStock(gridControl, args.row)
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
</script>
```
### SelectedRowsUpdated
This event is invoked every time the number of selected rows changes. The second argument passed to the method has the following properties:

* selectedValues - An array of selected primary key values
```c#
...
invoiceGrid.ClientEvents[GridClientEvent.SelectedRowsUpdated] = "showSelectedRows";
...
```
```js
<script>
    function showSelectedRows(gridControl, args) {
        alert(`The following values are currently selected => ${args.selectedValues}`)
    }
</script>
```
### ValidateUpdate
This event can be used to apply client-side validation when a user attempt to apply changed made to [editable](grid-column#edit-bool) columns. The event is invoked for each grid row that contains modified values. You can use the [columnValue](grid-client-api#columnvalue) method to get the current value of an editable column in the form or the database value for a non-editable column. Validation is deemed to have failed if the client-side [highlightError](grid-client-api#highlightError) method is called or the message property is set to a value. If validation fails then the update is cancelled.

The second parameter passed to the method contains the following properties.

* message - The message displayed to the user if validation fails.
```c#
...
productForm.ClientEvents[GridClientEvent.ValidateUpdate] = "validateReorderLevel";
...
```
```js
  function validateReOrderLevel(gridControl, args) {
      if (gridControl.columnValue("discontinued", args.row) && gridControl.formControlValue("ReorderLevel") > 0) {
          gridControl.highlightError("ReorderLevel");
          args.message = `Re-order level must be zero for discontinued products`;
      }
  }
```
### ViewDialogUpdated
This event is invoked every time the content of the View Dialog is updated and provides an opportunity to customise the content. The second argument passed to the method has the following properties:

* viewDialog - A reference to the view dialog object

### FileDownload
This event is invoked whenever an exported file is created and provides an opportunity to customise the download file name. The second argument passed to the method has the following properties:

* link - A reference to the HTML anchor tag that controls the download

extension - The extension of the file to be downloaded
```c#
...
gridModel.ClientEvents[GridClientEvent.FileDownload] = "setFileName";
...
@functions
{
    string CleanTableName(string tableName)
    {
        return tableName.Split(".").Last().Replace("[", "").Replace("]", "").Replace(" ", "");
    }
}
...
```
```js
<script>
function setFileName(sender, args) { 
    args.link.download = "@(CleanTableName(Model.TableName))." + args.extension
}
</script>
```
## Enums
### AggregateType
Defines the type of Aggregate associated with a [GridColumn](grid-column#Aggregate-AggregateType)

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
