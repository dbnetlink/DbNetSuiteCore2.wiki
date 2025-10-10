## Overview

The Form component generates a collection of HTML form controls that facilitate the updating, inserting and deleting of database records.

For example, below are 2 linked forms used to maintain customers and their orders

<img alt="image" src="https://github.com/user-attachments/assets/0ed8fb34-17cb-470e-b678-171631ca8e64" />


This example was created with the following code
````
```csharp
@{
    var customerForm = new FormModel(DataSourceType.SQLite, "FormNorthwind(sqlite)", "Customers") { Insert = true, Delete = true, Caption = "Customers" };
    customerForm.Columns = new List<FormColumn>() {
        new FormColumn("CustomerID") { TextTransform = TextTransform.Uppercase},
        new FormColumn("CompanyName") {Required = true},
        new FormColumn("ContactName"),
        new FormColumn("ContactTitle"),
        new FormColumn("Address") { ColSpan = 2},
        new FormColumn("City"),
        new FormColumn("Region"),
        new FormColumn("PostalCode"),
        new FormColumn("Country"),
        new FormColumn("Phone"),
        new FormColumn("Fax")
    };

    var orderForm = new FormModel("Orders") { Insert = true, Delete = true, Caption = "Orders" };
    orderForm.Columns = new List<FormColumn>() {
        new FormColumn("OrderID"),
        new FormColumn("CustomerID") { ForeignKey = true, DataOnly = true},
        new FormColumn("EmployeeID")  { Lookup = new Lookup("Employees", "EmployeeID", "LastName || ',' || FirstName"),Required = true },
        new FormColumn("OrderDate"),
        new FormColumn("RequiredDate"),
        new FormColumn("ShippedDate"),
        new FormColumn("ShipVia") { Lookup = new Lookup("Shippers", "ShipperId", "CompanyName"),Required = true },
        new FormColumn("Freight") { Format = "c" },
        new FormColumn("ShipName") { ColSpan = 2},
        new FormColumn("ShipAddress") { ColSpan = 2},
        new FormColumn("ShipCity"),
        new FormColumn("ShipRegion"),
        new FormColumn("ShipPostalCode"),
        new FormColumn("ShipCountry")
    };

    customerForm.LinkedControl = orderForm;

    @(await new DbNetSuiteCore.Control(HttpContext).Render(customerForm))
    @(await new DbNetSuiteCore.Control(HttpContext).Render(orderForm))
}
```
````
Creating Form components requires the configuration of 2 types of object, the [FormModel](https://github.com/v1/docs/constructors) and the [FormColumn](https://github.com/v1/docs/constructors-1)

## Form Model

### Constructor
The constructors for the FormModel object pass in the minimal information required in order to be able to render a form control and differ slightly based on the data source being used.

They can be grouped by the type of data source used as follows

MSSQL, PostgreSQL, MySQL and SQLite
For relational databases (MSSQLServer, PostgreSQL, MySQL and SQLite) the constructor always has the following 3 arguments (or 4 if passing parameters to a stored procedure)

dataSourceType (DataSourceType enum) - The type of database (MSSQLServer, PostgreSQL, MySQL and SQLite)

connectionAlias (string) - The connection alias or full connection string for the database

tableName (string) - The table name.

See below for examples of constructors
```csharp
...
var employeeForm = new FormModel(DataSourceType.SQLite, "Chinook", "Employees");
...
var ordersForm = new FormModel(DataSourceType.PostgreSql, "Sakila", "salesorder");
...
var billForm = new FormModel(DataSourceType.MSSQL, "AdventureWorks", "Person.BillOfMaterials");
...
```
#### Excel and JSON
Excel and JSON data source types are not supported by the Form control

#### MongoDB
The constructor for MongoDB is similar to that for relational databases except that the database name must be suppled as an additional property

dataSourceType (DataSourceType enum) - MongoDB

connectionAlias (string) - The connection to the MongoDB server (either as a connection alias or the full url)

tableName (string) - The name of the MongoDB database collection

In addition the name of the MongoDB database must be supplied in the supplementary DatabaseName property.

```csharp
...
var moviesForm = new FormModel(DataSourceType.MongoDB, "MongoDb(remote)", "movies") { DatabaseName = "sample_mflix" };
...
var ordersForm = new FormModel(DataSourceType.MongoDB, "mongodb://localhost:27017/", "Orders") { DatabaseName = "Northwind" };
...
```
#### File System
The FileSystem data source is not supported by the Form control

## Properties
### Caption (string)
Add a caption (title) to form control
```csharp
...
customerForm.Caption = "Customers";
...
```


### ClientEvents (Dictionary<FormClientEvent, string>)
Assigns the name of client-side method invoked in response to the type of event specified. Details of the different types of event can be found here
```csharp
...
productForm.ClientEvents[FormClientEvent.ValidateUpdate] = "validateReOrderLevel";
...
```
```javascript
<script>
    function validateReOrderLevel(formControl, args) {
        if (formControl.formControlValue("discontinued") && formControl.formControlValue("ReorderLevel") > 0) {
            formControl.highlightError("discontinued");
            formControl.highlightError("ReorderLevel");
            args.message = `Re-order level must be zero for discontinued products`;
        }
    }
</script>
```
Client-side events are covered more fully in the Events and Client-side API sections

### Columns (IEnumerable<FormColumn>)
The Columns property allows you to define the table columns that will editable in the form. Each column is defined using the FormColumn object which allows properties to be associated with the column.
```csharp
...
 var productForm = new FormModel(DataSourceType.SQLite, "FormNorthwind(sqlite)", "Products") { Insert = true, Delete = true, LayoutColumns = 3 };
 productForm.Columns = new List<FormColumn>() {
     new FormColumn("ProductID","ID") { DataOnly = true},
     new FormColumn("ProductName", "Name"),
     new FormColumn("SupplierID","Supplier") { Lookup = new Lookup("Suppliers", "SupplierId", "CompanyName"),Required = true },
     new FormColumn("CategoryID","Category") { Lookup = new Lookup("Categories", "CategoryID", "CategoryName"),Required = true, HelpText = "Select a category for the product" },
     new FormColumn("QuantityPerUnit", "Qty"){ InitialValue = 0},
     new FormColumn("UnitPrice", "Price") {Required = true,InitialValue = 0, MinValue = 0, MaxValue = 100, Format = "c" },
     new FormColumn("UnitsInStock", "Stock") {Required = true,InitialValue = 0, MinValue = 0 },
     new FormColumn("UnitsOnOrder", "On Order") {Required = true,InitialValue = 0 },
     new FormColumn("ReorderLevel", "Re-order Level") {Required = true,InitialValue = 0, MaxValue = 50, LookupRange = Enumerable.Range(0,50) },
     new FormColumn("Discontinued") {DataType = typeof(bool), InitialValue = true, HelpText = "Discontinued products must have a re-order level of 0"}
 };
...
```
### DatabaseName (string)
Specifies the name of the MongoDB database. MongoDB only.
```csharp
var moviesForm = new FormModel(DataSourceType.MongoDB, "MongoDb(remote)", "movies") { DatabaseName = "sample_mflix" };
```
### Delete (bool)
Setting the Delete property to true adds a button to the toolbar that allows a user to delete the current record. The user is always asked to confirm the deletion.

### FixedFilter (string)
Defines a filter that restricts the rows returned to the form. All searching in the form is in the context of this filter. For RDBMS data sources the property can used in conjunction with the FixedFilterParameters property which makes it easier to use non-string data types such as dates in the filter
```csharp
...
productForm.FixedFilter = "UnitPrice > 50";
...
```
For MongoDB the filter must be expressed in the form of JSON that can be deserialized into a BsonDocument
```csharp
...
customersForm.FixedFilter = "{\"Country\": {\"$eq\": \"USA\"}}"; // Country = 'USA'
...
customersForm.FixedFilter = "{\"CompanyName\": {\"$regex\": \"^b\", \"$options\": \"i\"}}"; // Company name starts with 'b'
...
```
### FixedFilterParameters (List<DbParameter>)
Used in conjunction with the FixedFilter property to supply a parameterised filter which makes it easier to define filter values such as dates
```csharp
...
invoiceForm.FixedFilter = "InvoiceDate >= @EarliestDate";
invoiceForm.FixedFilterParameters = new List<DbParameter>() { new DbParameter("@EarliestDate", DateTime.Today.AddDays(-60))};
...
```
FixedFilterParameters is only supported for the MSSQL, MySql, PostgreSql and SQLite data source types.
### Insert (bool)
Setting the Insert property to true adds a button to the toolbar that allows a user to add a new record to the table.

### LayoutColumns (int)
The individual form controls are presented using the CSS grid system which allows for a large degree of flexibility in the layout. By default the form is laid out using 4 columns but this can be changed using the LayoutColumns property. Individual controls can use the ColSpan and RowSpan properties to increase the amount of space that control takes in the layout.

In the example below the number of LayoutColumns is set to 3 and the Title, Address and Notes fields have been made larger through use of the ColSpan property

```csharp
var employeeForm = new FormModel(DataSourceType.SQLite, "FormNorthwind(sqlite)", "Employees") { LayoutColumns = 4};
employeeForm.Columns = new List<FormColumn>()
{
    new FormColumn("EmployeeID") { PrimaryKey = true},
    new FormColumn("LastName"),
    new FormColumn("FirstName"),
    new FormColumn("BirthDate"),
    new FormColumn("Title") { ColSpan = 2 },
    new FormColumn("TitleOfCourtesy"),
    new FormColumn("HireDate"),
    new FormColumn("ReportsTo") {Lookup = new Lookup("employees","EmployeeID","LastName || ',' || FirstName")},
    new FormColumn("Notes") {ControlType = FormControlType.TextArea, TextAreaRows = 10, ColSpan = 3, RowSpan = 4},
    new FormColumn("Address") {ControlType = FormControlType.TextArea, TextAreaRows = 2},
    new FormColumn("City"),
    new FormColumn("Region"),
    new FormColumn("PostalCode"),
    new FormColumn("Country"),
    new FormColumn("HomePhone"),
    new FormColumn("Extension"),      
};
```
### LinkedControl (ComponentModel)
The **LinkedControl **property allows a child control (form or grid) to be linked to the form. The parent form must define a column as a PrimaryKey and child control must define the column to be matched against as a ForeignKey

```csharp

var customerForm = new FormModel(DataSourceType.MSSQL, "Northwind", "Customers") { Insert = true, Delete = true };
 customerForm.Columns = new List<FormColumn>() {
     new FormColumn("CustomerID") { TextTransform = TextTransform.Uppercase},
     new FormColumn("CompanyName") {Required = true},
     ...,
     new FormColumn("Fax") 
 };

 var ordersGrid = new GridModel("Orders") { };
 ordersGrid.Columns = new List<GridColumn>() {
     new GridColumn("OrderID"),
     new GridColumn("CustomerID") { ForeignKey = true},
     new GridColumn("EmployeeID")  { Lookup = new Lookup("Employees", "EmployeeID", "LastName || ',' || FirstName") },
     ...,
     new GridColumn("ShipCountry")
 };

 customerForm.LinkedControl = ordersGrid;

 <div style="display:flex;flex-direction:column;gap:5px">
    <div>@(await new DbNetSuiteCore.Control(HttpContext).Render(customerForm))</div>
    <div>@(await new DbNetSuiteCore.Control(HttpContext).Render(ordersGrid))</div>
</div>
```
Note that the constructor for the child control models only require the table/view name as an argument as the DataSourceType and ConnectionAlias properties are inherited from the parent model.

It is possible to assign more than one child control to a parent form

### QueryLimit (Int32)
Limits the number of rows return by the form control. If the limit is reached a message is displayed in the toolbar
```csharp
...
moviesForm.QueryLimit = 200;
...
```

### ReadOnly (boolean)

Setting the ReadOnly property to true will override any other settings and make the form read only and prevent any updates. This can be useful if for example you wanted to prevent some users from being able to apply updates.
```csharp
...
customerForm.ReadOnly = (user.Role != "admin");
...
```
### Search (bool)
Controls the availability of the Search Dialog button in the toolbar. Set to true by default. The columns that appear in the search dialog are controlled by the grid column Search property.

### ToolbarPosition (ToolbarPosition)
Specifies the position or absence of the Grid toolbar. Default is Top
```csharp
...
invoiceLineGridModel.ToolbarPosition = ToolbarPosition.Hidden;
...
```