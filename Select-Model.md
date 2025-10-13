## Constructors

The constructors for the SelectModel object pass in the minimal information required in order to be able to render a grid control and differ slightly based on the data source being used.

They can be grouped by the type of data source used as follows

* [Relational Database](https://github.com/v1/docs/constructors#mssql-postgresql-mysql-and-sqlite)
* [Excel/JSON](https://github.com/v1/docs/constructors#excel-and-json)
* [MongoDB](https://github.com/v1/docs/constructors#mongodb)
* [File System](https://github.com/v1/docs/constructors#file-system)

### Relational Database
For relational databases (MSSQLServer, PostgreSQL, MySQL, Oracle and SQLite) the constructor always has the following 3 arguments (or 4 if passing parameters to a stored procedure)

* dataSourceType (DataSourceType enum) - The type of database (MSSQLServer, PostgreSQL, MySQL and SQLite)
* connectionAlias (string) - The connection alias or full connection string for the database
* tableName (string) - The table,view or stored procedure name. Mutiple tables/views can be specified along with join information.

For stored procedures there is an optional 4th parameters where the parameters stored procedure is supplied.

* parameters (List) - A list of named parameters with values expected by the stored procedure. If the stored procedure does not have any parameters an empty list should be supplied.

See below for examples of constructors
```cs
...
var employeeSelect = new SelectModel(DataSourceType.SQLite, "Chinook", "Employees");
...
var ordersSelect = new SelectModel(DataSourceType.PostgreSql, "Sakila", "salesorder");
...
var customerSelect = new SelectModel(DataSourceType.PostgreSql, "Sakila", "Customer join Address on Customer.Address_Id == Address.Address_Id join City on City.City_Id = Address.City_Id");
...
var ordersParameters = new List<DbParameter>() { new DbParameter("orderDate", new DateTime(2006, 5, 1)) };
var ordersSelect = new SelectModel(DataSourceType.MySql, "Northwind", "GetOrdersBeforeDate", ordersParameters);
...
```
### Excel and JSON
For for file or url data sources (Excel or JSON) the constructor always has the following 2 arguments:

* dataSourceType (DataSourceType enum) - The type of file (Excel or JSON)
* filePath (string) - The file name or url of the data source

For Excel there is an optional 3rd parameters where the name of the worksheet can be supplied

* sheetName (string) - The name of the specific worksheet where the workbook contains multiple sheets and you want to select a specific one by name

See below for examples of file/url constructors are below
```cs
...
var superstoreSelect = new SelectModel(DataSourceType.Excel, "/data/excel/superstore.csv");
...
var superstoreSelect = new SelectModel(DataSourceType.Excel, "/data/excel/stats.xlsx", "sheet5");
...
var superstoreSelect = new SelectModel(DataSourceType.Excel, "c:\\users\\username\\documents\\superstore.xlsx");
...
var employeesSelect = new SelectModel(DataSourceType.JSON, "/data/json/employees.json");
...
var employeesSelect = new SelectModel(DataSourceType.JSON, "c:\\users\\username\\documents\\employees.json");
...
var employeesSelect = new SelectModel(DataSourceType.JSON, "https://myapi.com/getemployees");
...
```
For the Excel data source type the file extension can be xlsx, xls or csv. The path to the file can be either relative (to the root of the web site) or absolute (file system) or in the case of a JSON file an absoute URL. For JSON data sources the url can point to to a JSON file or an end-point that serves JSON

JSON can also be provided as a string as in the example below. This gives the opporuntity to modify or transform a raw JSON data source before passing it to the grid control. e.g.
```cs
...
HttpClient client = new HttpClient();
string json = await client.GetStringAsync("https://api.nobelprize.org/v1/prize.json");
NobelPrizes nobelPrizes = System.Text.Json.JsonSerializer.Deserialize(json);
List<NobelPrizeLaureate> transformedList = nobelPrizes.prizes.Where(p => p.laureates != null).SelectMany(p => p.laureates.Select(l => new { p, l })).Select(x => new NobelPrizeLaureate(x.p, x.l)).ToList();
var nobelPrizeSelect = new SelectModel(DataSourceType.JSON, System.Text.Json.JsonSerializer.Serialize(transformedList));
...
```
### MongoDB
The constructor for MongoDB is similar to that for relational databases except that the database name must be suppled as an additional property

* dataSourceType (DataSourceType enum) - MongoDB
* connectionAlias (string) - The connection to the MongoDB server (either as a connection alias or the full url)
* tableName (string) - The name of the MongoDB database collection

In addition the name of the MongoDB database must be supplied in the additional DatabaseName property.
```cs
...
var moviesSelect = new SelectModel(DataSourceType.MongoDB, "MongoDb(remote)", "movies") { DatabaseName = "sample_mflix" };
...
var ordersSelect = new SelectModel(DataSourceType.MongoDB, "mongodb://localhost:27017/", "Orders") { DatabaseName = "Northwind" };
...
```
### File System
The constructor when using the File system as a data source require the data source type and the path to the root folder

* dataSourceType (DataSourceType enum) - FileSystem
* url (string) - The path to root folder (relative or absolute)
```cs
...
var pagesSelect = new SelectModel(DataSourceType.FileSystem, "../Pages");
...
var imagesSelect = new SelectModel(DataSourceType.FileSystem, "C:\\Users\\username\\documents\\images") ;
...
```