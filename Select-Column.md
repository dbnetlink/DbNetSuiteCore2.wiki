## Constructor
The constructors for the SelectColumn object pass in the minimal information required in order to be able to render a select column.

The constructor takes a single argument which is the name of the column in the data source

```cs
...
new SelectColumn("customer_id")
...
// If more than one table/view is selected and the same column name appears more than once it can be qualified by prefixing with the table/view name
new SelectColumn("customer.customer_id")
...
// If a column name contains a space it should be delimited by using the appropriate database delimiter characters
new SelectColumn("[Customer ID]"),
...
// Columns can also be combined using the syntax appropriate for the database
new SelectColumn("coalesce(Address,'') || ', ' || coalesce(City,'')"),
...
// For MongoDB only you can use the dot notation to navigate the JSON heirarchy 
new SelectColumn("tomatoes.viewer.rating")
...
// For the FileSystem data source use the only you can use the FileSystemColumn enum for a pre-defined list of column names 
new SelectColumn(FileSystemColumn.Name.ToString())
...
```

## Properties

### DataType (Type)
The DataType property allows you to coerce the data type of the column from one type to another. For example, SQLite does not have a specific DateTime type but using the DataType we can convert it to a DateTime for the purposes of formatting.
```cs
...
new SelectColumn("customer.create_date", "Created") {Format = "dd/MM/yy", DataType = typeof(DateTime), Filter = true},
...
```
### ForeignKey (bool)
The ForeignKey property is used to pair the foreign key column in a child select with the first column of the parent select and is used when linking selects together.
```razor
...
var invoiceLineSelectModel = new SelectModel("Invoice_items") { Caption = "Tracks"};
invoiceLineSelectModel.Columns = new List<SelectColumn>
{
    new SelectColumn("invoicelineid"),
    new SelectColumn("trackid") {Lookup = new Lookup("tracks","trackid","name")},
    new SelectColumn("invoiceid") {ForeignKey = true }
}; 

var invoiceSelectModel = new SelectModel("Invoices") { Caption = "Invoices" };
invoiceSelectModel.Columns = new List<SelectColumn>
{
    new SelectColumn("invoiceid"),
    new SelectColumn("invoicedate"),
    new SelectColumn("customerid") {ForeignKey = true }
};
var customerSelectModel = new SelectModel(DataSourceType.SQLite, "Chinook(sqlite)", "Customers") { Caption = "Customers" };
customerSelectModel.Columns = new List<SelectColumn>
{
    new SelectColumn("customerid"),
    new SelectColumn("firstname"),
};

customerSelectModel.LinkedControl = invoiceSelectModel;
invoiceSelectModel.LinkedControl = invoiceLineSelectModel;

@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(customerSelectModel))
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(invoiceSelectModel))
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(invoiceLineSelectModel))
...
```
### Format (string)
Supplies a formatting string to be applied to the column value when rendered in the select description.
```cs
...
new SelectColumn("UnitPrice", "Unit Price") {Format = "c", Aggregate = AggregateType.Sum},
...
new SelectColumn("wikiDataId") {Format = "<a target='_blank' href='https://www.wikidata.org/wiki/{0}'>WikiData</a>"}
...
```cs
For date/time values use a standard .Net date/time formatting string, for numeric values use a standard .Net numeric formatting string

For string formatting you can either use one of the standard string formatting constants or create your own formatting template using “{0}” as a placeholder to be replaced by the column value.

### Lookup (Lookup)
The Lookup property is used to replace a foreign key value with a textual description of that value without the need to join to the foreign key table. The constructor of the Lookup object takes 3 parameters

* tableName - The lookup table or view name
* keyColumn - The name of the foreign key column in the lookup table that corresponds to our column value
* descriptionColumn - The name of the column(s) that will provide the descriptive value
```cs
...
new SelectColumn("EmployeeId", "Employee Name") {Lookup = new Lookup("Employee", "EmployeeId", "CONCAT(LastName,', ',FirstName)")},
...
```
Here we are replacing the EmployeeId value with the name of the Employee

The Lookup information is also used when the the column Filter is set to create a drop-down selection list

### LookupEnum (Type)
By setting the LookupEnum property to the type of an Enum the column value will be transformed either to the name or the description of the related enum entry. For numeric columns the column value is matched on the numeric value of the enum and for string based column the value is matched against the enum name. The value returned from the enum will be the value in the description attribute (if available) otherwise it will be the name of the enum.

A LookupEnum can also be used to transform a boolean into a descriptive value instead of the default checkbox
```cs
...
new SelectColumn("MaritalStatus") {LookupEnum = typeof(MaritalStatusEnum)},
...
new SelectColumn("PayFrequency") {LookupEnum = typeof(PaymentEnum)},
...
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
### OptionGroup (bool)
The OptionGroup property designates a column as being the source for the select <optgroup> element which is used to group select options into categories.
```cs
...
var productSelect = new SelectModel(DataSourceType.SQLite, "Northwind(sqlite)", "Products join Categories on Products.CategoryID = Categories.CategoryID") { Searchable = true, Size = 20};
productSelect.Columns = new List<SelectColumn>()
{
    new SelectColumn("ProductID"),
    new SelectColumn("ProductName"),
    new SelectColumn("CategoryName") {OptionGroup = true}
};

var productsDropDownSelect = new SelectModel(DataSourceType.SQLite, "Northwind(sqlite)", "Products join Categories on Products.CategoryID = Categories.CategoryID") { Searchable = true };
productsDropDownSelect.Columns = new List<SelectColumn>()
{
    new SelectColumn("ProductID"),
    new SelectColumn("ProductName"),
    new SelectColumn("CategoryName") {OptionGroup = true}
};
...
```

In the context of the FileSystem data source the OptionGroup property can be used to present the contents of both the parent and child folders.
```cs
...
var fileSelect = new SelectModel(DataSourceType.FileSystem, "/data") {  Searchable = true};
fileSelect.Columns = new List<SelectColumn>()
{
    new SelectColumn(FileSystemColumn.Name.ToString()),
    new SelectColumn(FileSystemColumn.Folder.ToString()) { OptionGroup = true}
};
...
```
### RegularExpression (string)
The RegularExpression will transform a column value by applying the supplied regular expression against the column value.
```cs
...
// Use regular expression to get only the first image tag from a comma separated list
new SelectColumn("ImgLink", "Image") {Format = FormatType.Image, RegularExpression = @"^.*?(?=,)"},
...
```