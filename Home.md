# What is DbNetSuiteCore ?

**DbNetSuiteCore** is a set of configurable data-driven components that have been created to make it easy to create a web interface to present and update data from different sources such as databases, spreadsheets, api's and file systems and present it on a web page. It is implemented as a single Nuget package and can be added to any ASP.NET [Razor page](usage#razor-pages), [MVC view](usage#mvc-views) or [Blazor Server page](usage#blazor-server).

**DbNetSuiteCore** is ideal for prototyping and smaller department applications where speed of delivery is the key. No npm, no JS frameworks, no separate api's. While **DbNetSuiteCore** is configured with a server-side models it also has a simple client-api that allows it to interface with client-side code. For example, intregration with 3rd party components such as charting

Components can be linked together to create sophisticated UI's with a minimal amount of coding. The example below uses a [select](select-component) component to filter a [grid](grid-component) component which in turn is linked to a child grid component. Each of the grid components is linked to a [form](form-component) component to allow the data to be updated. 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/3f51b72b-ac4b-44ce-9a39-d1a8168a3951" />

```razor
@{
    var orderDetailsGrid = new GridModel(DataSourceType.SQLite, "Northwind", "[Order Details]");
    orderDetailsGrid.Columns = new List<GridColumn>
    {
        new GridColumn("OrderId", "Invoice Line ID") {ForeignKey = true },
        new GridColumn("ProductID", "Product")  {Lookup = new Lookup("Products","ProductID","ProductName")},
        new GridColumn("UNitPrice", "Price") { Format = "c"},
        new GridColumn("QUantity", "Quantity"),
        new GridColumn("UnitPrice*Quantity", "Cost") { Format = "c", DataType = typeof(Decimal)},
        new GridColumn("Discount", "Discount") { Format = "p"},
        new GridColumn( "UnitPrice*Quantity* (1-Discount)", "Net Cost") { Format = "c", DataType = typeof(Decimal)},
    };

    orderDetailsGrid.Caption = "Order Details";
    orderDetailsGrid.PageSize = 5;

    var orderDetailsForm = new FormModel(DataSourceType.SQLite, "Northwind", "[Order Details]");
    orderDetailsForm.Columns = new List<FormColumn>
    {
        new FormColumn("OrderId", "Invoice Line ID") {ForeignKey = true },
        new FormColumn("ProductID", "Product")  {Lookup = new Lookup("Products","ProductID","ProductName")},
        new FormColumn("UnitPrice", "Price") { Format = "c"},
        new FormColumn("QUantity", "Quantity"),
        new FormColumn("UnitPrice*Quantity", "Cost") { Format = "c", DataType = typeof(Decimal)},
        new FormColumn("Discount", "Discount") { Format = "p"}
    };
    orderDetailsForm.Caption = "Order Line";
    orderDetailsForm.LayoutColumns = 3;

    orderDetailsGrid.LinkedControl = orderDetailsForm;

    var orderGrid = new GridModel(DataSourceType.SQLite, "Northwind", "Orders");
    orderGrid.Columns = new List<GridColumn>
    {
        new GridColumn("OrderId", "Order ID") {PrimaryKey = true },
        new GridColumn("customerid", "Customer ID") {ForeignKey = true, DataOnly = true },
        new GridColumn("employeeid", "Employee") { Lookup = new Lookup("Employees","EmployeeID","coalesce(LastName,'') || ', ' || coalesce(FirstName,'')" ) },
        new GridColumn("OrderDate", "Ordered"),
        new GridColumn("RequiredDate", "Required"),
        new GridColumn("ShippedDate", "Shipped"),
        new GridColumn("Freight", "Cost") { Format = "c"}
    };
    orderGrid.LinkedControl = orderDetailsGrid;
    orderGrid.Caption = "Orders";
    orderGrid.PageSize = 5;

    var orderForm = new FormModel(DataSourceType.SQLite, "Northwind", "Orders");
    orderForm.Columns = new List<FormColumn>
    {
        new FormColumn("OrderId", "Order ID") {PrimaryKey = true },
        new FormColumn("employeeid", "Employee") { Lookup = new Lookup("Employees","EmployeeID","coalesce(LastName,'') || ', ' || coalesce(FirstName,'')" ) },
        new FormColumn("OrderDate", "Ordered"),
        new FormColumn("RequiredDate", "Required"),
        new FormColumn("ShippedDate", "Shipped"),
        new FormColumn("Freight", "Cost") { Format = "c"}
    }; 
    orderForm.Caption = "Order";

    orderGrid.LinkedControl = orderForm;
    orderForm.LayoutColumns = 3;

    var customerSelect = new SelectModel(DataSourceType.SQLite, "Northwind", "customers") { Caption = "Customers", EmptyOption = "Please select a customer", Searchable = true };

    customerSelect.Columns = new List<SelectColumn>
    {
        new SelectColumn("CustomerID"),
        new SelectColumn("coalesce(CompanyName,'') || ', ' || coalesce(Address,'') || ', ' || coalesce(City,'')") {DataType = typeof(String)}
    };
    customerSelect.LinkedControl = orderGrid;

    <div style="display:flex;flex-direction:column;row-gap:5px">
        <div> @(await new DbNetSuiteCore.Control(HttpContext).Render(customerSelect))</div>
        <div style="display:flex;flex-direction:row;column-gap:5px">
            <div>@(await new DbNetSuiteCore.Control(HttpContext).Render(orderGrid))</div>
            <div>@(await new DbNetSuiteCore.Control(HttpContext).Render(orderForm))</div>
        </div>
        <div style="display:flex;flex-direction:row;column-gap:5px">
            <div>@(await new DbNetSuiteCore.Control(HttpContext).Render(orderDetailsGrid))</div>
            <div>@(await new DbNetSuiteCore.Control(HttpContext).Render(orderDetailsForm))</div>
        </div>
    </div>
}

```
