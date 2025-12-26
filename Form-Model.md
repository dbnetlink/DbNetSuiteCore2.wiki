## Constructor
The constructors for the FormModel object pass in the minimal information required in order to be able to render a form control and differ slightly based on the data source being used. O

They can be grouped by the type of data source used as follows

#### Relational databases
For relational databases (MSSQLServer, PostgreSQL, MySQL, Oracle and SQLite) the constructor always has the following 3 arguments

* dataSourceType ([DataSourceType](#DataSourceType)) - The type of database (MSSQLServer, PostgreSQL, MySQL, Oracle and SQLite)
* connectionAlias (string) - The connection alias or full connection string for the database
* tableName (string) - The table name.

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

dataSourceType ([DataSourceType](#DataSourceType)) - MongoDB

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

### ClientEvents (Dictionary<[FormClientEvent](form-model#formclientevent), string>)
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

### Columns (IEnumerable<[FormColumn](form-column)>)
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
Defines a filter that restricts the rows returned to the form. All searching in the form is in the context of this filter. For RDBMS data sources the property can used in conjunction with the [FixedFilterParameters](#fixedfilterparameters-listdbparameter) property which makes it easier to use non-string data types such as dates in the filter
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
### FixedFilterParameters (List<[DbParameter](models#dbparameter)>)
Used in conjunction with the [FixedFilter](#fixedfilter-string) property to supply a parameterised filter which makes it easier to define filter values such as dates
```csharp
...
invoiceForm.FixedFilter = "InvoiceDate >= @EarliestDate";
invoiceForm.FixedFilterParameters = new List<DbParameter>() { new DbParameter("@EarliestDate", DateTime.Today.AddDays(-60))};
...
```
**FixedFilterParameters** is only supported for the MSSQL, MySql, PostgreSql, Oracle and SQLite data source types.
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

### ToolbarPosition ([ToolbarPosition](form-model#toolbarposition))
Specifies the position or absence of the Grid toolbar. Default is Top
```csharp
...
invoiceLineGridModel.ToolbarPosition = ToolbarPosition.Hidden;
...
```

## Methods
## Bind ([FormClientEvent](#FormClientEvent) eventType, string methodName)
The Bind method allows a client-side event to be linked to a JavaScript method using the name of that method

```c#
...
productForm.Bind(FormClientEvent.ValidateUpdate,"validateReOrderLevel");
productForm.Bind(FormClientEvent.ValidateDelete,"validateDelete");
...
```
```js
...
function validateReOrderLevel(formControl, args) {
    if (formControl.formControlValue("discontinued") && formControl.formControlValue("ReorderLevel") > 0) {
        formControl.highlightError("discontinued");
        formControl.highlightError("ReorderLevel");
        args.message = `Re-order level must be zero for discontinued products`;
    }
}

function validateDelete(formControl, args) {
    if (formControl.formControlDbValue("discontinued") == false) {
        formControl.highlightError("discontinued");
        args.message = `Only discontinued products can be deleted`;
    }
}
...
```
## Events
Events are a way in which you can interact with the form control [client-side API](https://github.com/v1/docs/form-client-side-api) and allows you to react to certain client-side events raised by the control using JavaScript

```c#
...
productForm.ClientEvents[FormClientEvent.ValidateUpdate] = "validateReOrderLevel";
productForm.ClientEvents[FormClientEvent.ValidateDelete] = "validateDelete";
...
```
```js
<script>
 function validateReOrderLevel(formControl, args) {
     if (formControl.formControlValue("discontinued") && formControl.formControlValue("ReorderLevel") > 0) {
         formControl.highlightError("discontinued");
         formControl.highlightError("ReorderLevel");
         args.message = `Re-order level must be zero for discontinued products`;
     }
 }

 function validateDelete(formControl, args) {
     if (formControl.formControlDbValue("discontinued") == false) {
         formControl.highlightError("discontinued");
         args.message = `Only discontinued products can be deleted`;
     }
 }
</script>

```
Invoked methods are passed a reference to the client-side grid object from which the client-side API can be accessed and a second parameter that has different properties depending on the event.

The following events are available

### Initialised
This event is fired once after the form control first loads.

### RecordLoaded
This event is fired every time a record is loaded.

### RecordDeleted
This event is fired after a record is deleted.

### RecordInserted
This event is fired after a record is inserted. If the primary key is auto-incremented the value for the record just inserted can be accessed via the **autoincrementValue** property on the second args parameter passed to the method

```csharp
...
categoriesForm.ClientEvents[FormClientEvent.RecordInserted] = "showId";
...
```

```js
function showId(sender, args)
{
    alert(args.autoincrementValue)
}
```

### RecordUpdated
This event is fired after a record is updated.

### ValidateUpdate
This event is invoked before a record is updated or added and allows for some custom client-side validation. You can use the [formControlValue](#) method to get the current value of the column in the form. Validation is deemed to have failed if the client-side [highlightError](#) method is called or the message property is set to a value. If validation fails then the update is cancelled.

The second parameter passed to the method contains the following properties.

* mode - The mode of the edit. Will be either Update or Insert
* message - The message displayed to the user if validation fails.
```c#
...
productForm.ClientEvents[FormClientEvent.ValidateUpdate] = "validateReorderLevel";
...
```
```js
function validateReorderLevel(formControl, args) {
    if (formControl.formControlValue("discontinued") && formControl.formControlValue("ReorderLevel") > 0) {
        formControl.highlightError("discontinued");
        formControl.highlightError("ReorderLevel");
        args.message = `Re-order level must be zero for discontinued products`;
    }
}
```
### ValidateDelete
This event is invoked before a record is deleted and allows for some custom client-side validation. Validation is deemed to have failed if the client-side highlightError method is called or the message property is set to a value. If validation fails then the delete is cancelled.

The second parameter passed to the method contains the following property.

* message - The message displayed to the user if validation fails.

### ConfigureHtmlEditor
If you are using one of the supportred WYSIWYG Html editors then this event can be used to supply additional configuration values such as the license key.

The second parameter passed to the method contains the following properties.

* configuration - The configuration object passed to the editor
* columnName - The name of the column for which the HTML editor is bing configured

## Enums
### DataSourceType
Defines the type of data source used for the control

* SQLite
* MSSQL
* MySql
* PostgreSql
* Oracle
* MongoDB
```c#
...
var employeeForm = new FormModel(DataSourceType.SQLite, "Chinook", "Employees");
...
var ordersForm = new FormModel(DataSourceType.PostgreSql, "Sakila", "salesorder");
...
var billForm = new FormModel(DataSourceType.MSSQL, "AdventureWorks", "Person.BillOfMaterials");
...
```
### FormClientEvent
Defines the type of client-side event when linking client-side methods to form events.

* Initialised
* RecordLoaded
* RecordUpdated
* RecordInserted
* RecordDeleted
* ValidateUpdate
* ValidateDelete
* ConfigureHtmlEditor
```c#
...
productForm.ClientEvents[FormClientEvent.ValidateUpdate] = "validateReOrderLevel";
...
companiesForm.ClientEvents[FormClientEvent.ConfigureHtmlEditor] = "addLicenseKey";
...
```
### FormControlType
Controls the type of form control rendered when assigned to the [ControlType](https://github.com/v1/docs/formcolumn-properties#controltype) property

* Auto
* Text
* CheckBox
* TextArea
* Password
* Color
* Date
* Email
* Hidden
* Number
* Time
* TimeWithSeconds
* Url
* DateTime
* SelectMultiple

### HtmlEditor
Specifies the type of HTML editor to use in the HtmlEditor property

* [TinyMCE](https://www.tiny.cloud/docs/tinymce/latest/)
* [Froala](https://froala.com/)
* [CKEditor](https://ckeditor.com/docs/ckeditor5/latest/index.html)

### ReadOnlyMode
Specifies values for the FormColumn [ReadOnly](#) property

* InsertAndUpdate
* InsertOnly
* UpdateOnly

### TextTransform
Used with the [TextTransform]() column property to fix the casing of entered text.

* Uppercase
* Lowercase

### ToolbarPosition
Defines the location of the toolbar

* Top
* Bottom