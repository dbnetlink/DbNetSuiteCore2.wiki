## Constructors

The constructors for the SelectModel object pass in the minimal information required in order to be able to render a grid control and differ slightly based on the data source being used.

They can be grouped by the type of data source used as follows

* [Relational Database](https://github.com/v1/docs/constructors#mssql-postgresql-mysql-and-sqlite)
* [Excel/JSON](https://github.com/v1/docs/constructors#excel-and-json)
* [MongoDB](https://github.com/v1/docs/constructors#mongodb)
* [File System](https://github.com/v1/docs/constructors#file-system)

### Relational Database
For relational databases (MSSQLServer, PostgreSQL, MySQL, Oracle and SQLite) the constructor always has the following 3 arguments (or 4 if passing parameters to a stored procedure)

* dataSourceType ([DataSourceType](select-model#DataSourceType)) - The type of database (MSSQLServer, PostgreSQL, MySQL, Oracle and SQLite)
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

* dataSourceType ([DataSourceType](select-model#DataSourceType)) - The type of file (Excel or JSON)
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

* dataSourceType ([DataSourceType](select-model#DataSourceType)) - MongoDB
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

* dataSourceType ([DataSourceType](select-model#DataSourceType)) - FileSystem
* url (string) - The path to root folder (relative or absolute)
```cs
...
var pagesSelect = new SelectModel(DataSourceType.FileSystem, "../Pages");
...
var imagesSelect = new SelectModel(DataSourceType.FileSystem, "C:\\Users\\username\\documents\\images") ;
...
```
## Properties
### Cache (bool)
If set to true it will cache the data source in memory to improve performance. Only applies to the JSON data source type
```cs
...
ordersSelect.Cache = true;
...
```
### Caption (string)
Add a caption (title) to the select control
```cs
...
countrySelect.Caption = "Country";
...
```

### ClientEvents (Dictionary<[SelectClientEvent](#SelectClientEvent), string>)
Assigns the name of client-side method invoked in response to the type of event specified. Details of the different types of event can be found here
```razor
...
invoiceSelect.ClientEvents[SelectClientEvent.OptionSelected] = "highlightQuantity";
...
<img id="flowerImage" />
```
```js
<script>
    function showImage(selectControl, args) {
        var selectedOption = args.selectedOptions[0]
        document.querySelector("#flowerImage").src = selectedOption.dataset.path
    }
</script>
```
Client-side events are covered more fully in the Events and Client-side API sections

### Columns (IEnumerable<[SelectColumn](select-column)>)
The Columns property allows you to define the list columns to be selected from the table(s)/view(s). Each column is defined using the SelectColumn object which allows additional properties to be associated with the column.
```cs
...
var productsSelect = new SelectModel(DataSourceType.SQLite, "Northwind", "Products");
productsSelect.Columns = new List<SelectColumn>() {
	new SelectColumn("ProductID"),
	new SelectColumn("ProductName")
};
...
```
The first column in the **Columns** list is always the value property of the select option. If only one column is defined then this column is also used for the text value. If a second column is defined then the value of this column is used for the text value. Any subsequent columns defined will have their values assigned as data attributes on the option element.

In the example below the column values are presented in a table in the page when an option is selected using the client-side showEmployee method which takes the data attribute values and updates the table cells with them
```razor
var employeeSelect = new SelectModel(DataSourceType.SQLite, "Northwind(sqlite)", "Employees") { Caption = "Employees", Searchable = true, Layout = LayoutType.Row };
employeeSelect.Columns = new List<SelectColumn>()
{
    new SelectColumn("EmployeeID"),
    new SelectColumn("coalesce(LastName,'') || ', ' || coalesce(FirstName,'') as full_name"),
    new SelectColumn("LastName"),
    new SelectColumn("FirstName"),
    new SelectColumn("Title"),
    new SelectColumn("TitleOfCourtesy"),
    new SelectColumn("BirthDate"),
    new SelectColumn("HireDate"),
    new SelectColumn("Address"),
    new SelectColumn("City"),
    new SelectColumn("Region"),
    new SelectColumn("PostalCode"),
    new SelectColumn("Country"),
    new SelectColumn("HomePhone"),
    new SelectColumn("Extension"),
    new SelectColumn("Photo"),
    new SelectColumn("Notes"),
    new SelectColumn("ReportsTo") {Lookup = new Lookup("employees","EmployeeID","LastName || ',' || FirstName")}
}; 

employeeSelect.ClientEvents[SelectClientEvent.OptionSelected] = "showEmployee";

@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(employeeSelect))
<hr />
<table>
    @foreach (var column in employeeSelect.Columns.Skip(2).ToList())
    {
        <tr>
            <td style="font-weight:bold">@column.Expression</td>
            <td id="@column.Expression.ToLower()"></td>
        </tr>
    }
</table>
```
```js
<script>
function showEmployee(selectControl, args) {
    let selectedOption = args.selectedOptions[0]

    for (var name in selectedOption.dataset) {
        var el = document.querySelector(`#${name}`)
        if (!el) {
            continue
        }
        if (name == 'photo') {
            el.innerHTML = `<img src="data:image/jpg;base64,${selectedOption.dataset[name]}" style="max-height:100px"/>`
        }
        else {
            el.innerText = selectedOption.dataset[name]
        }
    }
}
</script>
```

### DatabaseName (string)
Specifies the name of the MongoDB database. MongoDB only.
```cs
var moviesSelect = new SelectModel(DataSourceType.MongoDB, "MongoDb(remote)", "movies") { DatabaseName = "sample_mflix" };
```
### Distinct (bool)
If set to true the options return from the data source will only contain distinct (de-duplicated) values
```cs
var countrySelect = new SelectModel(DataSourceType.SQLite, "DbNetSuiteCore(sqlite)", "cities") { Caption = "Country", Distinct = true };
```
### EmptyOption (string)
If you want to avoid having an initial value automatically selected you can use the EmptyOption property to specify the text of the first option which will have an empty value. Typically this would be an invitation for the user to select a value.
```cs
var customerSelect = new SelectModel(DataSourceType.SQLite, "Northwind(sqlite)", "customers") { EmptyOption = "Please select a customer", Caption = "Customers" };
```
### FixedFilter (string)
Defines a filter that restricts the rows returned to the grid. All searching and filtering done in grid is in the context of this filter. For RDBMS data sources the property can used in conjunction with the FixedFilterParameters property which makes it easier to use non-string data types such as dates in the filter
```cs
 var excelFileSelect = new SelectModel(DataSourceType.FileSystem, "/data/excel") { FixedFilter = "(IsDirectory = 1 or Extension in ('xlsx','xls','csv'))" };
```
For MongoDB the filter must be expressed in the form of JSON that can be deserialized into a BsonDocument
```cs
...
customersSelect.FixedFilter = "{\"Country\": {\"$eq\": \"USA\"}}"; // Country = 'USA'
...
customersSelect.FixedFilter = "{\"CompanyName\": {\"$regex\": \"^b\", \"$options\": \"i\"}}"; // Company name starts with 'b'
...
```
### FixedFilterParameters (List<[DbParameter](models#dbparameter)>)
Used in conjunction with the FixedFilter property to supply a parameterised filter which makes it easier to define filter values such as dates
```cs
...
invoiceSelect.FixedFilter = "InvoiceDate >= @EarliestDate";
invoiceSelect.FixedFilterParameters = new List<DbParameter>() { new DbParameter("@EarliestDate", DateTime.Today.AddDays(-60))};
...
```
**FixedFilterParameters** is only supported for the MSSQL, MySql, PostgreSql, Oracle and SQLite data source types.

### Layout ([LayoutType](#layouttype))
Controls the layout of the select, search and caption elements of the control. The value can be either Column (default) or Row.
```cs
...
Layout = LayoutType.Row
...
```
#### Column layout
<img alt="image" height="100px" src="https://github.com/user-attachments/assets/13f5f6d7-20bd-46b2-860b-624c69ebbcad" />

#### Row Layout
<img alt="image" width="500px" src="https://github.com/user-attachments/assets/c89624e8-9793-47b2-85d3-e2be4737dcf1" />

### LinkedControl(ComponentModel)
The LinkedControl property allows a child control (either a grid or another select) to be assigned to a parent select. The parent select will use the selected option Value as the PrimaryKey and the child control must define a column as a ForeignKey against which it will be matched.
```razor
@{
    var citySelect = new SelectModel("cities") { Caption = "City", Searchable = true };
    citySelect.Columns = new List<SelectColumn>
    {
        new SelectColumn("id") {PrimaryKey = true },
        new SelectColumn("name"),
        new SelectColumn("state_id") { ForeignKey = true }
    };

    var stateSelect = new SelectModel("cities") { Caption = "State", Distinct = true };
    stateSelect.Columns = new List<SelectColumn>
    {
        new SelectColumn("state_id") {PrimaryKey = true },
        new SelectColumn("state_name"),
        new SelectColumn("country_id") { ForeignKey = true}
    };
    stateSelect.LinkedControl = citySelect;

    var countrySelect = new SelectModel(DataSourceType.SQLite, "DbNetSuiteCore(sqlite)", "cities") { Caption = "Country", Distinct = true };
    countrySelect.Columns = new List<SelectColumn>
    {
        new SelectColumn("country_id") {PrimaryKey = true },
        new SelectColumn("country_name")
    };
    countrySelect.LinkedControl = stateSelect;
}
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(countrySelect))
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(stateSelect))
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(citySelect))
```

Note that the constructor for the child control models only require the table/view name as an argument as the DataSourceType and ConnectionAlias properties are inherited from the parent model.

It is possible to assign more than one child control to a parent select
```cs
var productsGrid = new GridModel(DataSourceType.SQLite, "Northwind(sqlite)", "Products");
productsGrid.Columns = new List<GridColumn>() {
	new GridColumn("ProductID") { PrimaryKey = true },
	new GridColumn("ProductName"),
	new GridColumn("SupplierID","Supplier") { Lookup = new Lookup("Suppliers", "SupplierId", "CompanyName"), Filter = FilterType.Default },
	new GridColumn("CategoryID","Category") { ForeignKey = true,  Lookup = new Lookup("Categories", "CategoryID", "CategoryName"), Filter = FilterType.Default },
	new GridColumn("QuantityPerUnit", "Qty."),
	new GridColumn("UnitPrice","Price") { Format = "c"},
	new GridColumn("UnitsInStock", "Stock"),
	new GridColumn("UnitsOnOrder","On Order"),
	new GridColumn("ReorderLevel"),
	new GridColumn("Discontinued") { DataType = typeof(Boolean), Filter = FilterType.Default, LookupEnum = typeof(DiscontinuedEnum)}
};

var productSelect = new SelectModel(DataSourceType.SQLite, "Northwind(sqlite)", "Categories") { Caption = "Category"};
productSelect.Columns = new List<SelectColumn>()
{
    new SelectColumn("CategoryID"),
    new SelectColumn("CategoryName")
};
productSelect.LinkedControl = productsGrid;

@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(productSelect))
@(await new DbNetSuiteCore.GridControl(HttpContext).Render(productsGrid))
```
### QueryLimit (Int32)
Limits the number of options returned by the select control.
```cs
...
moviesSelect.QueryLimit = 200;
...
```
### RowSelection ([RowSelection](#RowSelection))
Defines the behaviour of row selection. There are 3 options.

* Single - Only single option can be selected an at any one time (default)
* Multiple - Multiple options can be selected. Only valid if the number of visible options is more than 1 which is defined by the Size property
* None - Initial option selection is disabled
```cs
...
invoiceSelect.RowSelection = RowSelection.Multiple;
invoiceSelect.Size = 10;
...
```
### Searchable (bool)
If set to true the component will render a search box that allows the list of options to be searched
```cs
var productSelect = new SelectModel(DataSourceType.SQLite, "Northwind(sqlite)", "Products join Categories on Products.CategoryID = Categories.CategoryID") { Searchable = true, Size = 10};
```
### Size (Int32)
Defines the number of visible options
```cs
...
customerSelect.Size = 10;
...
```
## Methods

### Bind ([SelectClientEvent](#selectclientevent) eventType, string methodName)
The Bind method allows a client-side event to be linked to a JavaScript method using the name of that method
```cs
...
stateSelect.Bind(SelectClientEvent.OptionsLoaded,"setStateCaption");
stateSelect.Bind(SelectClientEvent.OptionsLoaded,"setCityCaption");
...
```
```js
...
function setStateCaption(selectControl, args) { 
    selectControl.setCaption(`State (${selectControl.parentControl.select.selectedOptions[0].text})`);
}

function setCityCaption(selectControl, args) {
    selectControl.setCaption(`City (${selectControl.parentControl.select.selectedOptions[0].text})`);
}
...
```
## Events
Events are a way in which you can interact with the select control client-side API and allows you to react to certain client-side events raised by the control using JavaScript

```razor
...
 var fileSelect = new SelectModel(DataSourceType.FileSystem, "/data/files") {  Searchable = true};
 fileSelect.Columns = new List<SelectColumn>()
 {
     new SelectColumn(FileSystemColumn.Name.ToString())
 };

 fileSelect.ClientEvents[SelectClientEvent.OptionSelected] = "showImage";

 @(await new DbNetSuiteCore.SelectControl(HttpContext).Render(fileSelect))
...
```
```js
<script>
    function showImage(selectControl, args) {
        var selectedOption = args.selectedOptions[0]
        document.querySelector("#flowerImage").src = selectedOption.dataset.path
    }
</script>
```
Invoked methods are passed a reference to the client-side select object from which the client-side API can be accessed and a second parameter that has different properties depending on the event.

The following events are available

### Initialised
This event is fired once after the select first loads.

### OptionsLoaded
This event is fired every time the options in the select are loaded. For example, after [searching](https://github.com/v1/docs/selectmodel-properties#searchable) the options or when a [linked](https://github.com/v1/docs/selectmodel-properties#linkedcontrol) select has it’s options refreshed due to a change in the parent select.

### OptionSelected
This event is invoked whenever an option is selected. The second argument passed to the method has the following properties:

selectedOptions - An array of the selected options. The array will only every contain 1 option unless the [RowSelection](select-model#rowselection) property has been set to multiple

```razor
  var employeeSelect = new SelectModel(DataSourceType.SQLite, "Northwind(sqlite)", "Employees") { Caption = "Employees" };
  employeeSelect.Columns = new List<SelectColumn>()
  {
      new SelectColumn("EmployeeID"),
      new SelectColumn("coalesce(LastName,'') || ', ' || coalesce(FirstName,'') as full_name"),
      new SelectColumn("LastName"),
      new SelectColumn("FirstName"),
      new SelectColumn("Title"),
      new SelectColumn("TitleOfCourtesy"),
      new SelectColumn("BirthDate"),
      new SelectColumn("HireDate"),
      new SelectColumn("Address"),
      new SelectColumn("City"),
      new SelectColumn("Region"),
      new SelectColumn("PostalCode"),
      new SelectColumn("Country"),
      new SelectColumn("HomePhone"),
      new SelectColumn("Extension"),
      new SelectColumn("Photo"),
      new SelectColumn("Notes"),
      new SelectColumn("ReportsTo") {Lookup = new Lookup("employees","EmployeeID","LastName || ',' || FirstName")}
  }; 

  employeeSelect.ClientEvents[SelectClientEvent.OptionSelected] = "showEmployee";

  @(await new DbNetSuiteCore.SelectControl(HttpContext).Render(employeeSelect))
    <hr />
    <table>
        @foreach (var column in employeeSelect.Columns.Skip(2).ToList())
        {
            <tr>
                <td style="font-weight:bold">@column.Expression</td>
                <td id="@column.Expression.ToLower()"></td>
            </tr>
        }
    </table>

```
```js
<script>
    function showEmployee(selectControl, args) {
        let selectedOption = args.selectedOptions[0]

        for (var name in selectedOption.dataset) {
            var el = document.querySelector(`#${name}`)
            if (!el) {
                continue
            }
            if (name == 'photo') {
                el.innerHTML = `<img src="data:image/jpg;base64,${selectedOption.dataset[name]}" style="max-height:100px"/>`
            }
            else {
                el.innerText = selectedOption.dataset[name]
            }
        }
    }
</script>
```

## Enums
### LayoutType
Controls the layout of the select, [Searchable](#Searchable-bool) and [Caption](#caption-string) elements

* Column
* Row

### SelectClientEvent
Defines the type of client-side event when linking client-side methods to select events.

* Initialised
* OptionsLoaded
* OptionSelected

### RowSelection
Controls the behaviour of the [RowSelection](#RowSelection-rowselection) property

* Single
* Multiple
* None