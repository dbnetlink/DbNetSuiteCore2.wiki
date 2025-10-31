The **GridColumn** model defines properties for each column of the **GridModel** [Columns](Grid-Model#columns-ienumerablegridcolumn) property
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
## Properties
### Aggregate ([AggregateType](grid-model#AggregateType))
Defines the type of Aggregate associated with a column. When an Aggregate is assigned to at least one column the data is automatically grouped by the non-aggregate columns
```c#
...
var productColumns = new List<GridColumn>
{
    new GridColumn("ProductName", "Product"),
    new GridColumn("UnitPrice", "Unit Price") {Format = "c", Aggregate = AggregateType.Sum} ,
    new GridColumn("Quantity", "Qty") {Aggregate = AggregateType.Sum},
    new GridColumn("(UnitPrice*Quantity)", "Price") {Format = "c", Aggregate = AggregateType.Sum, DataType = typeof(Decimal)},
};
...
```
In the example above the data will be grouped by ProductName with summary values provided for the aggregated columns

### DataType (Type)
The DataType property allows you to coerce the data type of the column from one type to another. For example, SQLite does not have a specific DateTime type but using the DataType we can convert it to a DateTime for the purposes of formatting.
```c#
...
new GridColumn("customer.create_date", "Created") {Format = "dd/MM/yy", DataType = typeof(DateTime), Filter = true},
...
```
### DataOnly (bool)
The DataOnly property returns the column value as a data attribute of the row instead of a visible column. Typically you might make PrimaryKey or ForeignKey columns DataOnly as the values often mean little to a user. This can be also useful when you need the column value for some client-side code integration.
```c#
...
new GridColumn("InvoiceId", "Invoice ID") {PrimaryKey = true, DataOnly = true},
...
```

### Filter ([FilterType](grid-model#filtertype))
For columns with the Filter property set an input box or drop-down list will appear below the column heading that allows the user to filter the data based on values in the column.
```c#
...
new GridColumn("OrderID") {Filter = FilterType.Default},
new GridColumn("CustomerID", "Customer") {Filter = FilterType.Default, Lookup = new Lookup("Customers", "CustomerID", "CompanyName")},
new GridColumn("EmployeeID", "Employee") {Filter = FilterType.Default, Lookup = new Lookup("Employees", "EmployeeID", "LastName + ',' + FirstName")},
new GridColumn("OrderDate") {Filter = FilterType.Default},
new GridColumn("RequiredDate") {Filter = FilterType.Default},
new GridColumn("ShippedDate"),
new GridColumn("ShipVia") {Filter = FilterType.Default, Lookup = new Lookup("Shippers", "ShipperID", "CompanyName")},
new GridColumn("Freight"),
new GridColumn("ShipName"),
new GridColumn("ShipAddress"),
new GridColumn("ShipCity") {Filter = FilterType.Distinct},
new GridColumn("ShipRegion") {Filter = FilterType.Distinct},
new GridColumn("ShipPostalCode"),
new GridColumn("ShipCountry") {Filter = FilterType.Distinct}
...
```
For Filter columns set to FilterType.Default where the Lookup property has been defined a drop-down list is created to allow a value to be selected, for columns where no Lookup has been defined a input box is created to allow free text searches.

The search behaviour of the filter input box varies depending on the data type of the column

For string columns any filter search tokens are applied as having wildcard characters at each end using the like operator

For numeric or date columns are matched will column values that are equal to the token unless preceed by one of the following operators

* \>= (Greater than or equal to)
* <= (Less than or equal to)
* < (Less than)
* \> (Greater than)
* != or <> (Not equal to)

For Filter columns set to FilterType.Distinct a filter will created as drop-down selection populated with distinct values from the column data.

### ForeignKey (bool)
The ForeignKey property is used to pair the foreign key column in a child grid with the PrimaryKey column of the parent grid and is used when linking or nesting grids.
```c#
...
invoiceGrid.Columns = new List<GridColumn>
{
    new GridColumn("invoiceid", "Invoice ID") ,
    new GridColumn("customerid", "Customer ID") {ForeignKey = true },
    new GridColumn("invoicedate", "Date"),
    ...
};
...
```
var customerGrid = new GridModel(DataSourceType.SQLite, "Chinook(sqlite)", "Customers");
customerGrid.Columns = new List<GridColumn>
{
    new GridColumn("customerid", "CustomerID") {PrimaryKey = true },
    new GridColumn("firstname", "Forename"),
    new GridColumn("lastname", "Surname"),
    ...
};
customerGrid.LinkedGrid = invoiceGrid;
...
```
### FormColumn([FormColumn](form-column))
When assigned the FormColumn property will make a grid column editable by rendering the cell value inside a form control. Values in that column can then be modfied and the changed applied to the database. The form controls can be configured with additional properties in common with [Form columns](form-column). You must also include at least one other column that is defined as a primary key.
```cs
...
 productGrid.Columns = new List<GridColumn>() {
     new GridColumn("ProductID","ID") { DataOnly = true, PrimaryKey = true},
     new GridColumn("ProductName", "Name") {FormColumn = new FormColumn() { Required = true, MinLength = 3, MaxLength = 50 } },
     new GridColumn("SupplierID","Supplier") {FormColumn = new FormColumn() {Required = true}, Lookup = new Lookup("Suppliers", "SupplierId", "CompanyName") },
     new GridColumn("CategoryID","Category") { Lookup = new Lookup("Categories", "CategoryID", "CategoryName"),FormColumn = new FormColumn() {Required = true, HelpText = "Select a category for the product" } },
     new GridColumn("QuantityPerUnit", "Qty"){FormColumn = new FormColumn() },
     new GridColumn("UnitPrice", "Price") {FormColumn = new FormColumn() {Required = false }, Format = "c" },
     new GridColumn("UnitsInStock", "Stock") {FormColumn = new FormColumn() { Required = false, MinValue = 0 } },
     new GridColumn("UnitsOnOrder", "On Order") {FormColumn = new FormColumn() { Required = false } },
     new GridColumn("ReorderLevel", "Re-order Level") {FormColumn = new FormColumn() {Required = true, MaxValue = 50, LookupRange = Enumerable.Range(0,50) } },
     new GridColumn("Discontinued") { DataType = typeof(bool), FormColumn = new FormColumn(){HelpText = "Discontinued products must have a re-order level of 0" } }
 };
...
```
### Format (string)
Supplies a formatting string to be applied to the column value when rendered in the table cell.
```c#
...
new GridColumn("UnitPrice", "Unit Price") {Format = "c", Aggregate = AggregateType.Sum},
...
new GridColumn("Discount") { Format = "p"},
...
new GridColumn("customer.email", "Email Address") {Format = FormatType.Email },
...
new GridColumn("website") {Format = FormatType.Url},
...
new GridColumn("latitude & ',' & longitude", "Mapx") {Format = "<a target='_blank' href='https://www.google.com/maps/place/{0}'>Map</a>"},
new GridColumn("wikiDataId") {Format = "<a target='_blank' href='https://www.wikidata.org/wiki/{0}'>WikiData</a>"}
...
```
For date/time values use a standard .Net date/time formatting string, for numeric values use a standard .Net numeric formatting string

For string formatting you can either use one of the standard string formatting constants or create your own formatting template using “{0}” as a placeholder to be replaced by the column value.

### HelpText (string)
Specifies help text for an editable column that will appear as a tooltip when hovering over the form control. See form column for more detail

### Image ([Image](models#image))
The Image property is used to provide information about the format of binary image data stored in a database column and the size of the image in the grid row
```c#
...
new GridColumn("Photo") { Image = new Image(ImageType.Jpeg, 50)},
...
```
### InitialSortOrder ([SortOrder](grid-model#sortorder))
By default when a grid loads it will be sorted by the values in the first column in ascending order. If you want the grid to be initially sorted by a different column or order then you can use the InitialSortOrder property
```c#
...
new GridColumn("LastName", "Surname") {InitialSortOrder = SortOrder.Asc},
...
```
### Label (string)
Usually supplied as and argument to the constructor the Label property is used to override default label generated from the column name
```c#
...
new GridColumn("QuantityPerUnit", "Quantity"),
...
```
### Lookup ([Lookup](models#lookup))
The Lookup property is used to replace a foreign key value with a textual description of that value without the need to join to the foreign key table. The constructor of the Lookup object takes 3 parameters

* tableName - The lookup table or view name
* keyColumn - The name of the foreign key column in the lookup table that corresponds to our column value
* descriptionColumn - The name of the column(s) that will provide the descriptive value
```c#
...
new GridColumn("EmployeeId", "Employee Name") {Lookup = new Lookup("Employee", "EmployeeId", "CONCAT(LastName,', ',FirstName)")},
...
```
Here we are replacing the EmployeeId value with the name of the Employee

The Lookup information is also used when the the column Filter is set to create a drop-down selection list

### LookupEnum (Type)
By setting the LookupEnum property to the type of an Enum the column value will be transformed either to the name or the description of the related enum entry. For numeric columns the column value is matched on the numeric value of the enum and for string based column the value is matched against the enum name. The value returned from the enum will be the value in the description attribute (if available) otherwise it will be the name of the enum.

A LookupEnum can also be used to transform a boolean into a descriptive value instead of the default checkbox
```c#
...
new GridColumn("MaritalStatus") {LookupEnum = typeof(MaritalStatusEnum)},
...
new GridColumn("PayFrequency") {LookupEnum = typeof(PaymentEnum)},
...
```
```c#
public enum MaritalStatusEnum
{
    [Description("Married")]
    M,
    [Description("Single")]
    S
}

public enum PaymentEnum
{
    [Description("By Month")]
    Monthly = 2,
    [Description("By Week")]
    Weekly = 1
}
```
### MaxLength (int)
Specifies the maximum length in characters that an editable column can be. See form column for more detail

### MaxValue (object)
Specifies the maximum value for an editable column can be. See form column for more detail

### MinLength (int)
Specifies the minimum length in characters that an editable column can be. See form column for more detail

### MinValue (object)
Specifies the minimum value for an editable column can be. See form column for more detail

### Pattern (string)
Specifies a regular expression pattern that can be used to validate an editable column that will appear as a tooltip when hovering over the form control. See form column for more detail

### PrimaryKey (bool)
The PrimaryKey property designates a column as containing unique primary key values and is required if you want to make use of the ViewDialog or link/nest a child grid.
```c#
 var employeeGrid = new GridModel(DataSourceType.SQLite, "Northwind(sqlite)", "Employees") {  };
 employeeGrid.ViewDialog = new ViewDialog() { MaxWidth = 300, MaxHeight = 400, LayoutColumns = 2 };
 employeeGrid.Columns = new List<GridColumn>()
 {
     new GridColumn("EmployeeID") {PrimaryKey = true},
     new GridColumn("LastName"),
     ...
 };
```
### RegularExpression (string)
The RegularExpression will transform a column value by applying the supplied regular expression against the column value.
```c#
...
// Use regular expression to get only the first image tag from a comma separated list
new GridColumn("ImgLink", "Image") {Format = FormatType.Image, RegularExpression = @"^.*?(?=,)"},
...
```
### Required (bool)
Specifies if a value for an editable column must be supplied. See form column for more detail

### Search (bool)
Controls the presence of the column in the Search Dialog. The default is true
```c#
...
new GridColumn("BillingCountry", "Country") { Search = true },
...
```
### SequenceName (string)
Specifies the name of the Oracle sequence that will generate the primary key value when adding a new record.

### Style (string)
The Style property allows a CSS style to be applied to the column.
```c#
...
new GridColumn("BillingCountry", "Country") { Style = "background-color:gold; color:steelblue;"},
...
```
### TextTransform ([TextTransform](grid-model#TextTransform))
Specifies if a value for an editable column should be forced to lower or uppercase. See form column for more detail

