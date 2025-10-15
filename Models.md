## DbParameter
The DbParameter model allow for database parameter values to be defined for the [FixedFilterParameters](Grid-Model#fixedfilterparameters-listdbparameter) or stored procedure parameters e.g.
```razor
...
var customersGridParameters = new List<DbParameter>() { new DbParameter("isactive", false) };
var customersGrid = new GridModel(DataSourceType.MySql, "Sakila(mysql)", "GetAllCustomers2", customersGridParameters);
@(await new DbNetSuiteCore.GridControl(HttpContext).Render(customersGrid))
...
var ordersGridParameters = new List<DbParameter>() { new DbParameter("orderDate", new DateTime(2006, 5, 1)) };
var ordersGrid = new GridModel(DataSourceType.MySql, "Northwind(mysql)", "GetOrdersBeforeDate", ordersGridParameters);
@(await new DbNetSuiteCore.GridControl(HttpContext).Render(ordersGrid))
...
```
## Image
The Image model is used to provide information about how an image stored as binary data in a database should be rendered

 public class Image
 {
     public ImageType ImageType { get; set; }
     public int MaxHeight { get; set; } = 30;
     public Image() { }
     public Image(ImageType imageType, int maxHeight = 30)
     {
         ImageType = imageType;
         MaxHeight = maxHeight;
     }
 }
...
new GridColumn("Photo") { Image = new Image(ImageType.Jpeg, 50)},
...
## Lookup
The Lookup class is used with the Lookup property to replace a foreign key value with a textual description of that value without the need to join to the foreign key table
```cs
public class Lookup
{
    public string TableName { get; set; } = string.Empty;
    public string KeyColumn { get; set; } = string.Empty;
    public string DescriptionColumn { get; set; } = string.Empty;
    public Lookup() { }
    public Lookup(string tableName, string keyColumn, string descriptionColumn)
    {
        TableName = tableName;
        KeyColumn = keyColumn;
        DescriptionColumn = descriptionColumn;
    }
}
```
## ViewDialog
The ViewDialog model is used to configure the View Dialog that can be used to display more detailed information about a selected row in a grid.
```cs
...
employeeGrid.ViewDialog = new ViewDialog() { MaxWidth = 300, MaxHeight = 400, LayoutColumns = 1 };
...
```
The **ViewDialog** model has the following properties:

* **LayoutColumns** - The number of columns over which the view dialog will distribute the grid columns
* **MaxHeight** - The maximum height of the dialog in pixels. If the height is exceeded then scrollbars will be added
* **MaxWidth**- The maximum width of the dialog in pixels. If the width is exceeded then scrollbars will be added