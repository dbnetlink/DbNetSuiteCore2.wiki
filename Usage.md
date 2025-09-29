Add DbNetSuiteCore to the ASP.Net Core pipeline
After installing the package update the program.cs file in your ASP.NET Core web application and add DbNetSuiteCore to the ASP.NET Core pipeline as follows:

```csharp
using DbNetSuiteCore.Middleware;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbNetSuiteCore();  // Add DbNetSuiteCore

builder.Services.AddRazorPages();

var app = builder.Build();

app.UseDbNetSuiteCore(); // Use DbNetSuiteCore

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
```
Add DbNetSuiteCore styles and client-side script modules to your page/view or layout
First include the styles that DbNetSuiteCore requires to your Razor page as follows. This should ideally be included in the HEAD section of your page.

```csharp
@DbNetSuiteCore.Resources.StyleSheet()    // This line emits the CSS styles needed by DbNetSuiteCore 
```
Next include the client-side script required by DbNetSuiteCore. This is typically added near the bottom of your page or layout.
```csharp
@DbNetSuiteCore.Resources.ClientScript()  // This line emits the client-side JS used by DbNetSuiteCore
```
If you are planning to use DbNetSuiteCore on multiple pages then it makes sense to create a Razor [Layout](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/layout) page with the styles and client-script already included. Note that you can use DbNetSuiteCore in conjunction with other libraries for example Bootstrap. In these situations it optimal to include those libraries after the DbNetSuiteCore libraries e.g.
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>DbNetSuiteCore</title>
@DbNetSuiteCore.Resources.StyleSheet()
<link rel="stylesheet" href="~/css/bootstrap.min.css" />
@await RenderSectionAsync("Styles", required: false)
</head>
<body>
<main style="padding:20px">
@RenderBody()
</main>
@DbNetSuiteCore.Resources.ClientScript()
<script src="~/js/bootstrap.min.js"></script>
@await RenderSectionAsync("Scripts", required: false)
</body>
</html>
```
Create a configurable model and then render the model in the page
When it comes to rendering a control then you need to create an instance of the component configuration model which gives DbNetSuiteCore all the information it needs to create the render the component. The model does not need to be created inside the Razor page, it can be created in a service or controller and then passed to the Razor page or view via the Page or View model. In the example below we are rendering a simple example of the Grid component

```csharp
GridModel customerGrid = new GridModel(DataSourceType.MSSQL, "Northwind", "Customers");
@(await new DbNetSuiteCore.GridControl(HttpContext).Render(customerGrid))
```
Here we are rendering a grid containing data from the Customers table in the MSSQL database in the connection string associated with the Northwind connection alias. The data will list data from all the columns in the table and will be navigable in 20 row pages and it will be sortable and searchable and the date will be exportable in HTML, CSV, JSON and Excel formats.

More typically particular columns will be selected from the data source which allows additional formatting and functionality to be added for the specified columns e.g.

```csharp
var productsGrid = new GridModel(DataSourceType.SQLite, "Northwind", "Products") { ViewDialog =  new ViewDialog() { LayoutColumns = 2 } };
productsGrid.Columns = new List<GridColumn>() {
    new GridColumn("ProductID") { PrimaryKey = true },
    new GridColumn("ProductName"),
    new GridColumn("SupplierID","Supplier") { Lookup = new Lookup("Suppliers", "SupplierId", "CompanyName"), Filter = true },
    new GridColumn("CategoryID","Category") { Lookup = new Lookup("Categories", "CategoryID", "CategoryName"), Filter = true },
    new GridColumn("QuantityPerUnit", "Qty."),
    new GridColumn("UnitPrice","Price") { Format = "c"},
    new GridColumn("UnitsInStock", "Stock"),
    new GridColumn("UnitsOnOrder","On Order"),
    new GridColumn("ReorderLevel"),
    new GridColumn("Discontinued") { DataType = typeof(Boolean)}
};
customerGrid.Bind(ClientEvent.RowTransform, "highlightGridLowStock");
customerGrid.Bind(ClientEvent.ViewDialogUpdated, "highlightViewLowStock");

@(await new DbNetSuiteCore.GridControl(HttpContext).Render(customerGrid))
```
Here we are are using the GridColumn class to specify which columns we want to display from the data source table and specifying some additional formatting information for that column. These will be covered in more detail in the API reference