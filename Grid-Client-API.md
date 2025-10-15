The client-side API allows client-side JavaScript code to interact with the client-side Grid component after it has been rendered in the page and gives an opportunity to customise the UI and behaviour of the grid control. In most case the client-side API is integrated via methods invoke via the Grid model [ClientEvents](#) property

## Grid Control
The grid control is a client-side JavaScript object that encapulates the client-side functionality available for each instance of a grid on a page. All client-side event handlers are passed a reference to this object as the first parameter

## Properties
### parentControl
Returns a reference to the parent control of a linked control.
```ts
parentControl: ComponentControl 
```
### childControls
Returns an object containing references to any linked child controls keyed on ID of the controls
```ts
childControls: Dictionary<ComponentControl>
```
## Methods
### columnCells
Returns a node list of all the cells in the current page for the supplied column name.
```ts
columnCells(columnName): NodeListOf<HTMLTableCellElement> 
```
#### Parameters
* columnName - the name of the column

### columnCell
Returns a reference to the table cell for the supplied column name and row. It returns null if not matching column is found.
```ts
columnCell(columnName: string, row: HTMLTableRowElement):HTMLTableCellElement|null
```
#### Parameters
* columnName - the name of the column
* row - reference to a table row
```cs
...
productsGrid.Bind(GridClientEvent.RowTransform, "highlightGridLowStock");
productsGrid.Bind(GridClientEvent.ViewDialogUpdated, "highlightViewLowStock");
...
```cs
```js
function highlightGridLowStock(gridControl, args) {
	highlightLowStock(gridControl, args.row);
	highlightDiscontinued(gridControl, args.row);
}

function highlightViewLowStock(gridControl, args) {
	highlightLowStock(args.viewDialog)
}

function highlightLowStock(control, row) {
	var unitsInStock = parseInt(control.columnValue("UnitsInStock", row));
	var reorderLevel = parseInt(control.columnValue("ReorderLevel", row));

	if (unitsInStock < reorderLevel) {
		if (row) {
			row.style.fontWeight = "bold";
		}
		let unitsInStockCell = control.columnCell("UnitsInStock", row);
		let reorderLevelCell = control.columnCell("ReorderLevel", row);

		unitsInStockCell.style.backgroundColor = "#CD6155"
		unitsInStockCell.style.color = "#F2D7D5";

		reorderLevelCell.style.backgroundColor = "#CD6155"
		reorderLevelCell.style.color = "#F2D7D5";
	}
}

function highlightDiscontinued(gridControl, row) {

	if (gridControl.columnValue("Discontinued", row) == "Active") {
		return
	}

	console.log(gridControl.columnValue("Discontinued", row))

	row.style.backgroundColor = "whitesmoke";
	row.style.color = "gainsboro";
}
```
### columnSeriesData
Returns all the values for a grid column as a JSON array. Typically used to pass data to a JS charting library. The property [IncludeJsonData ](https://github.com/v1/docs/gridmodel-properties#includejsondata-bool)must be set to true for the JSON data to be available.
```ts
columnSeriesData(columnName: string) : []
```
#### Parameters
* columnName - the name of the column
```cs
...
var categorySalesChartGrid = new GridModel(DataSourceType.SQLite, "Northwind(sqlite)", "[Sales By Category]");
categorySalesChartGrid.Columns = new List<GridColumn>
{
    new GridColumn("CategoryName", "Category"),
    new GridColumn("ProductSales", "Total Sales") {Format = "c", Aggregate = AggregateType.Sum, DataType = typeof(Decimal)} ,
};
categorySalesChartGrid.IncludeJsonData = true;
categorySalesChartGrid.Bind(GridClientEvent.PageLoaded, "renderChart");
...
```
```js
let salesChart = null;

function renderChart(gridControl, args)
{
     if (salesChart)
     {
         salesChart.data.labels = gridControl.columnSeriesData("CategoryName");
         salesChart.data.datasets[0].data = gridControl.columnSeriesData("ProductSales");
         salesChart.update();
     }
     else
     {
         const ctx = document.getElementById('salesByCategory');
         salesChart = new Chart(ctx, {
           type: 'bar',
           data: {
             labels: gridControl.columnSeriesData("CategoryName"),
             datasets: [{
               label: 'Sales By Category',
                data: gridControl.columnSeriesData("ProductSales")
             }]
           }
         });
     }
}
```
### columnValue
Returns the value of a column for the supplied column name and row. If no row is supplied it will use the currently selected row. It returns null if not matching column is found. If called from a [ValidateUpdate](https://github.com/v1/docs/gridmodel-events#validateupdate) event handler then the row will be the currently validated modified row.
```ts
columnValue(columnName: string, row: HTMLTableRowElement) : string|null
```
Parameters
* columnName - the name of the column
* row - reference to a table row

### highlightError
For [editable](https://github.com/v1/docs/formcolumn-properties#edit-bool) columns, highlights the form control for the supplied column name as being in error. Typically called from a [ValidateUpdate](https://github.com/v1/docs/gridmodel-events#ValidateUpdate) event handler when the row is automatically set to the row currently being validated
```ts
highlightError(columnName: string, row:HTMLRowElement = null)
```
Parameters
* columnName - the name of the column
```js
function validateJournalEntry(formControl, args) { 
    if (formControl.formControlValue("debit").trim() == '' && formControl.formControlValue("credit").trim() == '') {
        formControl.highlightError("debit");
        formControl.highlightError("credit");
        args.message = "A debit or credit value must be specified";
    }  
}
```
### formControlDbValue
Returns the value (before editing) of the grid form element for the supplied column name and row
```ts
formControlDbValue(columnName: string, row: HTMLTableRowElement) : []
```
### formControlValue
Returns the current value of the grid form element for the supplied column name and row
```ts
formControlValue(columnName: string, row: HTMLTableRowElement) : []
```

### rowSeriesData
Returns all the values for a grid row as a JSON array. Typically used to pass data to a JS charting library. The property [IncludeJsonData ](https://github.com/v1/docs/gridmodel-properties#includejsondata-bool)must be set to true for the JSON data to be available.
```ts
rowSeriesData(columnName: string, columnValue:string, columnNames:string[]) : []
```
#### Parameters
* columnName - the name of the column to be matched to locate the row
* columnValue - the value used to match columnName
* columnNames - the names of the columns for which row values should be returned
```cs
...
 List<GridColumn> salesColumns = new List<GridColumn>()
 {
     new GridColumn("CategoryName", "Category") { Filter = FilterType.Distinct}
 };

 for (var i = 1; i <= 12; i++)
 {
     var monthName = new DateTime(2024, i, 1).ToString("MMMM");
     string columnTemplate = $"(case when strftime ('%d', OrderDate) = '{i.ToString("00")}' then {{0}} else 0 end) as {monthName.ToLower()}";
     GridColumn column = new GridColumn(string.Format(columnTemplate, "(Quantity * [order details].UnitPrice)"), monthName) { Aggregate = AggregateType.Sum, DataType = typeof(Decimal), Format = "c" };
     salesColumns.Add(column);
 }

 var salesGrid = new GridModel(DataSourceType.SQLite, "Northwind(sqlite)", "[order details] join products on [order details].productid = products.productid join categories on products.categoryid = categories.categoryid join orders on orders.orderid = [order details].orderid");
 salesGrid.Columns = salesColumns;
 salesGrid.Caption = "Sales By Category/Month";
 salesGrid.IncludeJsonData = true;
 salesGrid.ToolbarPosition = ToolbarPosition.Hidden;
 salesGrid.Bind(GridClientEvent.PageLoaded,"renderChart");
...
```
```js
var monthNames = ['January','Febrary','March','April','May','June','July','August','September','October','November','December'];
let salesChart = null;

function renderChart(gridControl)
{
    let datasets = [];

    var categories = gridControl.columnSeriesData("CategoryName")
    console.log(categories)

    for (var i = 0; i < categories.length; i++)
    {
        var dataset = {};
        var columnName = categories[i];
        dataset.label = columnName
        dataset.data = gridControl.rowSeriesData("CategoryName",columnName, monthNames)
        datasets.push(dataset)
    }
    if (salesChart)
    {
        salesChart.data.datasets = datasets;
        salesChart.update();
    }
    else
    {
        const ctx = document.getElementById('salesByCategory');
        salesChart = new Chart(ctx, {
            type: 'line',
            data: {
                labels: monthNames,
                datasets: datasets
                    },
            options: {
                elements: {
                    line: {
                        tension : 0.4  // smooth lines
                    },
                },
            },
        });
    }
}
```
setCaption
Sets the [Caption](https://github.com/v1/docs/properties) content for the grid component. The [Caption](https://github.com/v1/docs/properties) property must be given an initial value when configured.
```cs
...
var customerGridModel = new GridModel(DataSourceType.SQLite, "Chinook", "Customers") { Caption = "Customer List"};
...
```
```ts
setCaption(text: string)
```
Parameters

* text - the caption text
```cs
...
superstoreGrid.ClientEvents[GridClientEvent.PageLoaded] = "updateCaption";
...
productSelect.ClientEvents[SelectClientEvent.OptionSelected] = "getCaption";
...
```
```js
var caption = ''

function getCaption(selectControl, args)
{
    var selectedOption = args.selectedOptions[0]
    if (selectedOption.value != '') {
        caption = `Products - ${selectedOption.text} (${selectedOption.parentElement.label})`
    }
}

function updateCaption(gridControl, args) {
    gridControl.setCaption(caption)
}
```