# Overview 
The Grid component is a data grid component that makes it easy to render information from different data sources in a table format. It contains high levels of built in-functionality that are managed by a simple configuration in just a few lines of code.

For example, take this nesting of linked grid components

<img alt="image" src="https://github.com/user-attachments/assets/c983d128-59cb-4bb3-892a-0569c525876a" />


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