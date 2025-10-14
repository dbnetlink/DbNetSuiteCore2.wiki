Welcome to **DbNetSuiteCore** a data driven web reporting component for **.Net** Core [Razor page](usage#razor-pages), [MVC view](usage#mvc-views) or [Blazor Server page](usage#blazor-server). The component is designed to deliver exceptional functionality and performance with a minimal amount of coding. **DbNetSuiteCore** can be added to any **.Net** web application as a Nuget package and functions completely independently of any other elements of the page.

**DbNetSuiteCore** allows you to create web reports that can be sorted, searched, filtered, linked and nested with just a small amount of code.

**DbNetSuiteCore** currently supports the following data sources:

* MS SQL Server
* PostgreSQL
* Oracle
* MySQL
* MongoDB
* SQLite
* Excel(xlsx,xls, csv)
* JSON
* File System

At it's simplest **DbNetSuiteCore** can be added to any Razor page, MVC view or Blazor Server page with just a few lines of code.

### Razor
```razor
@page
@using DbNetSuiteCore.Enums
@using DbNetSuiteCore.Models

@Section Styles
{
    @DbNetSuiteCore.Resources.StyleSheet() @* Add the stylesheet *@
}
@{
    GridModel customerGrid = new GridModel(DataSourceType.SQLite, "Northwind", "Customers");
    @(await new DbNetSuiteCore.Control(HttpContext).Render(customerGrid))
}
@Section Script
{
    @DbNetSuiteCore.Resources.ClientScript() @* Add the client-side library *@
}
```
### MVC
```razor
@page
@using DbNetSuiteCore.Enums
@using DbNetSuiteCore.Models

@Section Styles
{
    @DbNetSuiteCore.Resources.StyleSheet() @* Add the stylesheet *@
}
@{
    GridModel customerGrid = new GridModel(DataSourceType.SQLite, "Northwind", "Customers");
    @(await new DbNetSuiteCore.Control(Context).Render(customerGrid)) @* Use Context instead of HttpContext *@
}
@Section Script
{
    @DbNetSuiteCore.Resources.ClientScript() @* Add the client-side library *@
}
```
### Blazor Server
```razor
@page "/Customers"
@attribute [StreamRendering]
@using DbNetSuiteCore.Models
@using DbNetSuiteCore.Constants
@using DbNetSuiteCore.Enums
@inject IHttpContextAccessor httpContextAccessor

<PageTitle>Customers</PageTitle>

<SectionContent SectionName="Styles">
    @DbNetSuiteCore.Blazor.Resources.StyleSheet()
</SectionContent>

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
    }; 
}

@(new DbNetSuiteCore.Blazor.Control(httpContextAccessor.HttpContext).Render(customerGridModel).Result)

<SectionContent SectionName="Scripts">
    @DbNetSuiteCore.Blazor.Resources.ClientScript()
</SectionContent>
```