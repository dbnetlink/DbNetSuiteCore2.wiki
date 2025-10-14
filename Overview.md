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

```razor
@page
@using DbNetSuiteCore.Enums
@using DbNetSuiteCore.Models

<!DOCTYPE html>
<html lang="en">
<head>
    @DbNetSuiteCore.Resources.StyleSheet() @* Add the stylesheet *@
</head>
<body>
    <main>
@{
    @* Pass the data source type, connection alias and table/view name to the model constructor *@
    GridModel customerGrid = new GridModel(DataSourceType.SQLite, "Northwind", "Customers");
    @* Render the grid control *@
    @(await new DbNetSuiteCore.Control(HttpContext).Render(customerGrid))
}
    </main>
    @DbNetSuiteCore.Resources.ClientScript() @* Add the client-side library *@
</body>
</html>
```