The **FormColumn** model defines properties for each column of the **FormModel** [Columns](Form-Model#columns-ienumerableformcolumn) property

## Constructor
The constructors for the FormColumn object pass in the minimal information required in order to be able to render a form control.

The first form of the constructor can be invoked with a single argument which is the name of the column.
```c#
...
new FormColumn("customer_id")
...
// If more than one table/view is selected and the same column name appears more than once it can be qualified by prefixing with the table/view name
new FormColumn("customer.customer_id")
...
// If a column name contains a space it should be delimited by using the appropriate database delimiter characters
new FormColumn("[Customer ID]"),
...
// For MongoDB only you can use the dot notation to navigate the JSON heirarchy 
new FormColumn("tomatoes.viewer.rating")
...
```
When supplying the column name only the control generates a label based on the column name. If you want to specify the column table you can pass it as the second argument to the constructor
```c#
...
new FormColumn("customer_id", "Customer No.")
...
```
If you want hide the database column name from inspection of the client-side code you can supply a column name alias as a 3rd argument by which you can reference the [column](form-client-api#formControlValue) in any client-side scripting events
```c#
new FormColumn("customer_id", "Customer No.", "FooBar1")
...
new FormColumn("ProductName", "Name", "FooBar2")
```
## Properties

### ColSpan (int)
The form model uses a grid system to layout the individual form controls with the overall number of colums controlled by the [LayoutColumns](form-model#layoutcolumns-int) property and the **ColSpan** property allows the width of the control to be extended by spanning multiple columns, the number of which are assigned to the property. Can be used in conjunction with the [RowSpan](#rowspan-int) property.
```c#
...
new FormColumn("Film_Id"),
new FormColumn("Title"){ColSpan = 3 },
new FormColumn("Description"){ColSpan = 4 },
...
```

### ControlType ([FormControlType](form-model#FormControlType))
Dictates the type form form control rendered for the column. By default the value is set to Auto which means the form control will make a best guess at what type of control to render based on information such as data type or of lookup options have been assigned. This can be overidden in most cases by assigning one of the control type below specifically.


| Control Type | Description |
| --- | --- |
| Auto | Default control type. Determined by other properties such as data type.|
| Text | Input with a type of text |
| CheckBox | Input with a type of checkbox |
| TextArea | Multiline TextArea element. Use TextAreaRows to defined the number of rows. |
| Password | Input with a type of password |
| Color | Input with a type of color |
| Date | Input with a type of date |
| Email | Input with a type of email |
| Hidden | Input with a type of hidden |
| Number | Input with a type of number |
| Url | Input with a type of url |
| Time | Input with a type of time (hh:mm) |
| TimeWithSeconds | Input with a type of time (hh:mm:ss) |
| DateTime | Input with a type of datetime |
| SelectMultiple | Select with the multiple attribute applied a size specified by the Size property |

### DataType (Type)
The DataType property allows you to coerce the data type of the column from one type to another. For example, SQLite does not have a specific DateTime type but using the DataType we can convert it to a DateTime for the purposes of formatting.
```c#
...
new FormColumn("customer.create_date", "Created") {Format = "dd/MM/yy", DataType = typeof(DateTime)},
...
```
### DataOnly (bool)
The DataOnly sets the control input type to hidden so that it is not displayed., Typically you might make PrimaryKey or ForeignKey columns DataOnly as the values often mean little to a user. This can be also useful when you need the column value for some client-side code integration.
```c#
...
new FormColumn("InvoiceId", "Invoice ID") {PrimaryKey = true, DataOnly = true},
...
```
### Disabled (bool)
Setting the Disabled property to true will visually grey out the input and prevent the user from changing the value. The element will also be skipped when tabbing through.

### ForeignKey (bool)
The ForeignKey property is used to pair the foreign key column in a child control with the PrimaryKey column of the parent control and is used when linking controls.
```c#
@{
    var customerForm = new FormModel(DataSourceType.SQLite, "FormNorthwind(sqlite)", "Customers") { Insert = true, Delete = true, Caption = "Customers" };
    customerForm.Columns = new List<FormColumn>() {
        new FormColumn("CustomerID") { TextTransform = TextTransform.Uppercase, PrimaryKey = true},
    };

    var orderForm = new FormModel("Orders") { Insert = true, Delete = true, Caption = "Orders" };
    orderForm.Columns = new List<FormColumn>() {
        new FormColumn("OrderID"),
        new FormColumn("CustomerID") { ForeignKey = true, DataOnly = true},
        ...
    };

    customerForm.LinkedControl = orderForm;

    @(await new DbNetSuiteCore.Control(HttpContext).Render(customerForm))
    @(await new DbNetSuiteCore.Control(HttpContext).Render(orderForm))
}
```
### Format (string)
Supplies a formatting string to be applied to the column value when rendered in the input control.
```c#
...
new FormColumn("UnitPrice", "Price") {Format = "c"},
...
new FormColumn("DiscountRate", "Discount") {Format = "0.00"},
...
```
For numeric values use a standard .Net numeric formatting string

Formatting of dates and date/times should be generally be left to the control as input control demands a standard universal format.

### HelpText (string)
The HelpText property provides means of adding some advisory help text to a control
```c#
...
new FormColumn("HireDate") { MaxValue = DateTime.Today, HelpText = "Hire date cannot be after today", InitialValue = DateTime.Today },
...
```
<img alt="image" src="https://github.com/user-attachments/assets/1bac21dd-d360-41a5-954d-72a06840631a" />


### HtmlEditor ([HtmlEditor](form-model#HtmlEditor))
The HtmlEditor property allows a column to be rendered as as a WYSIWYG HTML editor so allow HTML content to be edited. The value assigned to the property is an enum that controls the type of HTML editor.
```c#
...
new FormColumn("overview") {ColSpan = 4, HtmlEditor = HtmlEditor.TinyMCE }
...
companiesForm.ClientEvents[FormClientEvent.ConfigureHtmlEditor] = "addLicenseKey";
...
```
```js
...
function addLicenseKey(formControl, args) {
    args.configuration.licenseKey = "gpl";
}
```

The property will typically be used in conjunction with the [ConfigureHtmlEditor](#ConfigureHtmlEditor) event which can be used to apply custom configuration to the HTML editor

### InitialSortOrder ([SortOrder](form-model#SortOrder))
By default when a form loads it will be sorted by the values in the [PrimaryKey](primarykey-bool) column. If you want the grid to be initially sorted by a different column or order then you can use the **InitialSortOrder** property
```c#
...
new FormColumn("City") {InitialSortOrder =  SortOrder.Asc},
...
```
### InitialValue (object)
Sets a default value when adding a new record.
```c#
...
new FormColumn("Active") {InitialValue = true}
...
new FormColumn("HireDate") { InitialValue = DateTime.Today },
...
```
### Label (string)
Usually supplied as and argument to the constructor the Label property is used to override default label generated from the column name
```c#
...
new FormColumn("QuantityPerUnit", "Qty"),
...
```
### Lookup ([Lookup](models#lookup))
By default when using the Lookup, LookupDictionary, LookupEnum, LookupList or LookupRange properties the rendered control will be a drop-down select control. If you specify the ControlType to be SelectMultiple then the rendered control will be a list that allow the selection of multiple options. If you set the ControlType to be Text then the options will be used to render an input control with a datalist which is used a menu of suggested values for the input

The Lookup property is used to allow the user to select a foreign key database value based on a descriptive value from a drop-down selection control. The constructor of the Lookup object takes 3 parameters

* tableName - The lookup table or view name
* keyColumn - The name of the foreign key column in the lookup table that corresponds to our column value
* descriptionColumn - The name of the column(s) that will provide the descriptive value
```c#
...
new FormColumn("ReportsTo", "Reports To") {Lookup = new Lookup("Employee", "EmployeeId", "CONCAT(LastName,',',FirstName)")},
...
```
Here we are allowing the user to select the ReportsTo value from a list of employee names

### LookupDictionary (Dictionary<string,string>)
The LookupDictionary property allows a hidden value that is applied to the database to be selected based on a descriptive value
```c#
...
new FormColumn("Rating") {ColSpan = 2, LookupDictionary = new Dictionary<string, string>(){
    {"G", "General audiences (G)"},
    {"PG", "Parental Guidance (PG)" },
    {"PG-13", "Parents strongly cautioned (PG-13)"},
    {"R","Restricted (R)"},{"NC-17", "No children under 17 (NC-17)"}
}},
...
```

All of the different types of Lookup properties can be used a suggestion for an input field rather a direct selection by setting the control type to Text. In these cases the user can ignore the suggested values and supply their own value.
```c#
...
new FormColumn("Rating") {ControlType = FormControlType.Text, LookupDictionary = new Dictionary<string, string>(){
    {"G", "General audiences (G)"},
    {"PG", "Parental Guidance (PG)" },
    {"PG-13", "Parents strongly cautioned (PG-13)"},
    {"R","Restricted (R)"},{"NC-17", "No children under 17 (NC-17)"}
}},
...
```
### LookupEnum (Type)
By setting the LookupEnum property to the type of an Enum the column value will be transformed either to the name or the description of the related enum entry. For numeric columns the column value is matched on the numeric value of the enum and for string based column the value is matched against the enum name. The value returned from the enum will be the value in the description attribute (if available) otherwise it will be the name of the enum.

A LookupEnum can also be used to transform a boolean into a descriptive value instead of the default checkbox
```c#
...
  new FormColumn("MaritalStatus") {LookupEnum = typeof(MaritalStatusEnum)},
  new FormColumn("Gender") {LookupEnum = typeof(GenderEnum)},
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
public enum GenderEnum
{
     [Description("Male")]
     M,
     [Description("Female")]
     F
}
```
### LookupList (List<string>)
The LookupList property allows for lookup options to be supplied using a list of strings
```c#
...
new FormColumn("Special_Features") {RowSpan = 2, ControlType = FormControlType.SelectMultiple, LookupList = new List<string>(){"Behind the Scenes","Commentaries","Deleted Scenes","Trailers" }},
...
```

### LookupRange (IEnumerable<int>)
The LookupRange property is designed specifically for creating lists of numbers
```c#
...
new FormColumn("Rental_Duration","Duration (days)"){ControlType = FormControlType.Text,LookupRange = Enumerable.Range(3,5)},
...
```

### MaxLength (int)
Specifies a maximum number of characters that can be entered in an input field

### MaxValue (object)
Ensures that an entered value cannot be greater than the supplied value. Can be used in conjunction with MinValue to enforce a range.
```c#
...
new FormColumn("Release_Year") {MinValue = 2006, MaxValue = DateTime.Today.Year},
...
new FormColumn("HireDate") { MaxValue = DateTime.Today, HelpText = "Hire date cannot be after today"},
...
```
### MinLength (int)
Specifies a minimum number of characters that must be entered in an input field

### MinValue (object)
Ensures that an entered value cannot be greater than the supplied value. Can be used in conjunction with MaxValue to enforce a range.

### Pattern (string)
The Pattern property allows for a column to be validated against a regular expression pattern.
```c#
...
new FormColumn("Phone") { Pattern = "^(?:\\+1)?\\s?\\(?\\d{3}\\)?[-.\\s]?\\d{3}[-.\\s]?\\d{4}$", HelpText = "Please enter a valid US phone number"},
...
```

### PrimaryKey (bool)
The **PrimaryKey** property designates a column as containing a unique primary key value and is required by the form control. In most cases you don’t need to set the **PrimaryKey** property explicitly as it will be detected automatically from the database schema information.
```c#
 var employeeForm = new FormModel(DataSourceType.SQLite, "Northwind", "Employees") {  };
 employeeForm.Columns = new List<FormColumn>()
 {
     new FormColumn("EmployeeID") {PrimaryKey = true},
     new FormColumn("LastName"),
     ...
 };
```
### ReadOnly ([ReadOnlyMode](form-model#ReadOnlyMode))
The **ReadOnly** property is similar to the [Disabled](#disabled-bool) property in that it prevents any changes to the column. However the column is not greyed out and can be tabbed into.

The property can be set to one of the following values **InsertAndUpdate** (read only in Insert and Update modes), **InsertOnly** ( read only in Insert mode), **UpdateOnly** (read only in Update mode)
```c#
...
new FormColumn("Name") { ReadOnly = ReadOnlyMode.UpdateOnly},
...
```
### Required (boolean)
Setting the Required property true ensures that a value will entered when updating or adding a record

### RowSpan (int)
The form model uses a grid system to layout the individual form controls with the overall number of colums controlled by the LayoutColumns property and the RowSpan property allows the height of a control to be extended by spanning multiple rows, the number of which are assigned to the property. Can be used in conjunction with the ColSpan property.
```c#
...
new FormColumn("Special_Features") {RowSpan = 2, ControlType = FormControlType.SelectMultiple, LookupList = new List<string>(){"Behind the Scenes","Commentaries","Deleted Scenes","Trailers" }},
...
```

### Search (bool)
Controls the presence of the column in the Search Dialog. The default is true
```c#
...
new FormColumn("BillingCountry", "Country") { Search = true },
...
```
### Size (int)
Controls the number of rows visible in a multiple select.
```c#
...
new FormColumn("genres") { ControlType = FormControlType.SelectMultiple, 
LookupList = new List<string> { "Western","Comedy","Action","Adventure","Romance","Crime","Thriller",
"Biography","Drama","Documentary","Family","Short","History","Horror","Sci-Fi","Animation",
"Fantasy","Mystery","War","Musical","Sport"}, RowSpan = 3, Size = 10 },
...
```
### Style (string)
The Style property allows a CSS style to be applied to the column.
```c#
...
new FormColumn("BillingCountry", "Country") { Style = "background-color:gold;"},
...
```
### Suggest (bool)
The Suggest property is used to provide suggested values in a text input based on values already recorded in the database
```c#
...
new FormColumn("Description") { Suggest = true },
...
```
### TextAreaRows (int)
Defines the number of rows for a TextArea ControlType
```c#
...
new FormColumn("Address") {ControlType = FormControlType.TextArea, TextAreaRows = 2},
...
```
### TextTransform ([TextTransform](#form-model#text-transform))
Used to force the casing of entered text to be upper or lower case
```c#
...
new FormColumn("CustomerID") { TextTransform = TextTransform.Uppercase, MaxLength = 5},
...
```
### Unique(bool)
When set to true the Unique property will validate the entered value for uniqueness amongst the existing values
```c#
...
new FormColumn("Type") { UniqueId = true },
...
```