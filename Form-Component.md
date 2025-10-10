## Overview

The Form component generates a collection of HTML form controls that facilitate the updating, inserting and deleting of database records.

For example, below are 2 linked forms used to maintain customers and their orders

<img alt="image" src="https://github.com/user-attachments/assets/0ed8fb34-17cb-470e-b678-171631ca8e64" />


This example was created with the following code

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