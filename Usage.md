Add **DbNetSuiteCore** to the ASP.Net Core pipeline
After installing the package update the program.cs file in your ASP.NET Core web application and add **DbNetSuiteCore** to the ASP.NET Core pipeline as follows:

```csharp
using DbNetSuiteCore.Middleware;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbNetSuiteCore();  // ✅ Add DbNetSuiteCore

builder.Services.AddRazorPages();

var app = builder.Build();

app.UseDbNetSuiteCore();  // ✅ Use DbNetSuiteCore

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
```
Add **DbNetSuiteCore** styles and client-side script modules to your page/view or layout
First include the styles that **DbNetSuiteCore** requires to your Razor page as follows. This should ideally be included in the HEAD section of your page.

```razor
@DbNetSuiteCore.Resources.StyleSheet()    // This line emits the CSS styles needed by **DbNetSuiteCore** 
```
Next include the client-side script required by **DbNetSuiteCore**. This is typically added near the bottom of your page or layout.
```razor
@DbNetSuiteCore.Resources.ClientScript()  // This line emits the client-side JS used by **DbNetSuiteCore**
```
If you are planning to use **DbNetSuiteCore** on multiple pages then it makes sense to create a Razor [Layout](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/layout) page with the styles and client-script already included. Note that you can use **DbNetSuiteCore** in conjunction with other libraries for example Bootstrap. In these situations it optimal to include those libraries after the **DbNetSuiteCore** libraries e.g.
```razor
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
When it comes to rendering a control then you need to create an instance of the component configuration model which gives **DbNetSuiteCore** all the information it needs to create the render the component. The model does not need to be created inside the Razor page, it can be created in a service or controller and then passed to the Razor page or view via the Page or View model. In the example below we are rendering a simple example of the Grid component

```razor
GridModel customerGrid = new GridModel(DataSourceType.MSSQL, "Northwind", "Customers");
@(await new DbNetSuiteCore.GridControl(HttpContext).Render(customerGrid))
```
Here we are rendering a grid containing data from the Customers table in the MSSQL database in the connection string associated with the Northwind connection alias. The data will list data from all the columns in the table and will be navigable in 20 row pages and it will be sortable and searchable and the date will be exportable in HTML, CSV, JSON and Excel formats.

More typically particular columns will be selected from the data source which allows additional formatting and functionality to be added for the specified columns e.g.

```razor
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

@(await DbNetSuiteCore.Control.Create(HttpContext).Render(customerGrid))
```
Here we are are using the GridColumn class to specify which columns we want to display from the data source table and specifying some additional formatting information for that column. These will be covered in more detail in the API reference

**DbNetSuiteCore** will work with Razor pages, MVC views and Blazor server pages and it is easy to integrate the components with your own HTML layouts. The point at which you execute the **Render** method the component dictates where in the flow of HTML it will appear.

## Razor Pages

For example the code below will render 3 linked grid controls inside a Bootstrap tabbed interface.
```razor
@{ 
var invoiceLineGrid = new GridModel(DataSourceType.SQLite, "Chinook", "Invoice_items");
invoiceLineGrid.Columns = new List<GridColumn>
{
    new GridColumn("invoicelineid", "Invoice Line ID"),
    new GridColumn("invoiceid", "Invoice ID") {ForeignKey = true, DataOnly = true },
    new GridColumn("trackid", "Track ID") {Lookup = new Lookup("tracks","trackid","name")},
    ...
};

var invoiceGrid = new GridModel(DataSourceType.SQLite, "Chinook", "Invoices");
invoiceGrid.Columns = new List<GridColumn>
{
    new GridColumn("invoiceid", "Invoice ID") {PrimaryKey = true },
    new GridColumn("customerid", "Customer ID") {ForeignKey = true, DataOnly = true },
    ...
};
invoiceGrid.AddLinkedGrid(invoiceLineGrid);
invoiceGrid.ClientEvents[ClientEvent.RowSelected] = "setOrderDetailsTabLabel";

var customerGrid = new GridModel(DataSourceType.SQLite, "Chinook", "Customers");
customerGrid.Columns = new List<GridColumn>
{
    new GridColumn("customerid", "CustomerID") {PrimaryKey = true },
    ...
};
customerGrid.AddLinkedGrid(invoiceGrid);
customerGrid.ClientEvents[ClientEvent.RowSelected] = "setOrderTabLabel";

/* Start rendering the Bootstrap tab HTML with Grid controls in the content sections */

<div class="source">
    <ul class="nav nav-tabs" id="myTab" role="tablist">
        @Tab("Customers", true)
        @Tab("Orders", false)
        @Tab("Order Details", false)
    </ul>
    <div class="tab-content" id="linkedGrids">
        <div class="tab-pane fade show active" id="customers" role="tabpanel" aria-labelledby="customers-tab">
            @(await DbNetSuiteCore.Control.Create(HttpContext).Render(customerGrid))
        </div>
        <div class="tab-pane fade" id="orders" role="tabpanel" aria-labelledby="orders-tab">
            @(await DbNetSuiteCore.Control.Create(HttpContext).Render(invoiceGrid))
        </div>
        <div class="tab-pane fade" id="orderdetails" role="tabpanel" aria-labelledby="orderdetails-tab">
                @(await DbNetSuiteCore.Control.Create(HttpContext).Render(invoiceLineGrid))
        </div>
    </div>
</div>
}

<script type="text/javascript" class="source">
function setOrderTabLabel(grid, args) {
    $("button#orders-tab").html("Customer <b>" + grid.columnValue("customerid", args.selectedRow) + "</b> orders")
}

function setOrderDetailsTabLabel(grid, args) {
    $("button#orderdetails-tab").html("Invoice <b>" + grid.columnValue("invoiceid", args.selectedRow) + "</b> details")
}
</script>

@functions
{
    public static HtmlString Tab(string label, bool active)
    {
        string name = label.ToLower().Replace(" ", string.Empty);
        return new HtmlString($"<li class=\"nav-item\" role=\"presentation\"><button class=\"nav-link {(active ? "active" : string.Empty)}\" id=\"{name}-tab\" data-bs-toggle=\"tab\" data-bs-target=\"#{name}\" type=\"button\" role=\"tab\" aria-controls=\"{name}\" aria-selected=\"{active.ToString().ToLower()}\">{label}</button></li>");
    }
}

```

## MVC Views

DbNetSuiteCore will work with MVC in exactly the same way as Razor pages with the only difference being that you use the implict HttpContext reference you pass to the Render method is called **Context** instead of **HttpContext** e.g.
```razor
...
  @(await DbNetSuiteCore.Control.Create(Context).Render(customerGrid))
...
```



## Blazor Server
DbNetSuiteCore can be used with Blazor Server by simply using the Blazor namespace when rendering the client-side script, styles and models. For example include the Client-side script and styles in **App.razor** as follows

```razor
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <base href="/" />
    @DbNetSuiteCore.Blazor.Resources.StyleSheet()
    <link rel="stylesheet" href="bootstrap/bootstrap.min.css" />
    <link rel="stylesheet" href="app.css" />
    <link rel="stylesheet" href="DbNetSuiteCore.Blazor.styles.css" />
    <link rel="icon" type="image/png" href="favicon.png" />
    <HeadOutlet />
</head>

<body>
    <Routes />
    <script src="_framework/blazor.web.js"></script>
    @DbNetSuiteCore.Blazor.Resources.ClientScript()    
</body>

</html>
```
Then in your Blazor server page 
```razor
@page "/Customers"
@attribute [StreamRendering]
@using DbNetSuiteCore.Models
@using DbNetSuiteCore.Constants
@using DbNetSuiteCore.Enums
@inject IHttpContextAccessor httpContextAccessor
@inject IJSRuntime JSRuntime

<PageTitle>Customers</PageTitle>

@{
    var customerGridModel = new GridModel(DataSourceType.SQLite, "Chinook(sqlite)", "Customers");
    customerGridModel.Columns = new List<GridColumn>
    {
        new GridColumn("customerid", "CustomerID") {PrimaryKey = true },
        new GridColumn("firstname", "Forename"),
        new GridColumn("lastname", "Surname"),
        new GridColumn("email", "Email Address") {Format = FormatType.Email },
        new GridColumn("address", "Address"),
        new GridColumn("city", "City") { InitialSortOrder = SortOrder.Desc},
        new GridColumn("postalcode", "Post Code"),
    }; ;

    customerGridModel.PageSize = 5;
}

@DbNetSuiteCore.Blazor.Control.Create(httpContextAccessor).Render(customerGridModel)
```
Note that the **IHttpContextAccessor** that is passed to the Control method must be explicitly injected into the page. Note also that the **Render** method is not awaited as unlike Razor pages and MVC views Blazor does not support async methods when rendering a page.
