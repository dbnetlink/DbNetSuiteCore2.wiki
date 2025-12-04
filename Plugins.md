# Plugins

Plugins are a way of injecting custom server-side functionality by providing the type of a class to a control that implements one of a number of interfaces. The methods in these classes are invoked and passed a reference to the control model at runtime. The code within these classes can then be used to modify the behaviour of the control. 

## Interfaces

### IJsonTransformPlugin

```c#
namespace DbNetSuiteCore.Plugins.Interfaces
{
    public interface IJsonTransformPlugin    
    {
        public IEnumerable Transform(GridModel gridModel); 
    }
}
```
The **IJsonTransformPlugin** plugin allows you to transform a JSON data source from a file, end-point or string into a format that you want to provide as a data source for the grid control.

As an example, take the following end-point [Nobel prize winners](https://[api.nobelprize.org/v1/prize.json](https://api.nobelprize.org/v1/prize.json))

You can see from the data that there can be multiple winners for each prize and to display all the winners in a single cell we need to consolidate the winners of each prize into a single property that can be returned in the array of properties.

To do this we first create a series of classes into which the source JSON can be de-serialised. We then get the root class to implement the **IJsonTransformPlugin** interface. This means adding a Transform method to the root class which will accept a reference to the grid model and return an IEnumerable. The Transform method will be invoked at runtime and transform the JSON data into an IEnumerable that contains the data we want to display in the grid control.

```c#
public class NobelLaureatesPlugin : IJsonTransformPlugin
{
    public List<NobelPrize>? prizes { get; set; }

    public IEnumerable Transform(GridModel gridModel)
    {
        List<TransformedNobelPrizeList> list = (prizes ?? new List<NobelPrize>()).Select(p => new TransformedNobelPrizeList((p.year ?? string.Empty), (p.category ?? string.Empty), p.laureates ?? new List<Laureate>()) { }).ToList();
        return list;
    }
}

public class NobelPrize
{
    public string? year { get; set; }
    public string? category { get; set; }
    public List<Laureate>? laureates { get; set; }
}

public class TransformedNobelPrizeList
{
    public TransformedNobelPrizeList(string year, string category, List<Laureate> laureates)
    {
        this.year = year;
        this.category = category;
        this.laureates = LaureatesMarkUp(laureates);

    }
    public string? year { get; set; }
    public string? category { get; set; }
    public string? laureates { get; set; }

    private string LaureatesMarkUp(List<Laureate> laureates)
    {
        if (laureates == null)
        {
            return string.Empty;
        }
        return $"{string.Join("", laureates.Select(l => $"<p><b>{l.surname}, {l.firstname}</b> - {(l.motivation??string.Empty).Replace("\"","")}</p>").ToList())}";
    }
}

public class Laureate
{
    public string? id { get; set; }
    public string? firstname { get; set; }
    public string? surname { get; set; }
    public string? motivation { get; set; }
    public string? share { get; set; }
}
```
We can then assign the Plugin to the grid control as follows 

```C#
var gridModel = new GridModel(DataSourceType.JSON, "https://api.nobelprize.org/v1/prize.json");

gridModel.Columns = new List<GridColumn>()
{
        new GridColumn("Year") { Filter = FilterType.Distinct},
        new GridColumn("Category") {  Filter = FilterType.Distinct},
        new GridColumn("Laureates")
};

gridModel.JsonTransformPlugin = typeof(NobelPrizeTransform);
```

### ICustomGridPlugin

```c#
namespace DbNetSuiteCore.Plugins.Interfaces
{
    public interface ICustomGridPlugin
    {
        public bool ValidateUpdate(GridModel gridModel);
        public void Initialisation(GridModel gridModel);
        public void TransformDataTable(GridModel gridModel);
    }
}
```
The **ICustomGridPlugin** plugin allows you to apply custom behaviour to the grid control at particular points in the workflow of the grid control using a number of custom methods. All interface methods must be implemented by the plugin and any not required can either be empty, return a default value or throw a **NotImplementedException** exception (which will be ignored)

#### ValidateUpdate 

The **ValidateUpdate** method can be used to introduce custom server-side validation for an [editable grid](Grid-Column#formcolumn-formcolumn). If implemented returning false from the method will prevent the update from being applied with a message shown to the user. The method is called after all the built-in validation routines have been run and passed and just before the changes are applied.

In the following example we want to prevent a product record as being discontinued if the re-order level is greater than 0. We use the **ModifiedRows** property of the grid model to identify those rows that have been changed in the grid. It also uses the **FormValues** property to access the current values relevant to the validation. Setting the **InError** property of the modified row will highlight the row in error to the user. Setting the grid model **Message** property allows a custom error message to be provided instead of a generic message.

```c#
 public class ProductEditGridCustomisation : ICustomGridPlugin
 {
     public bool ValidateUpdate(GridModel gridModel)
     {
         foreach (var row in gridModel.ModifiedRows.Keys)
         {
             var reorderLevel = Convert.ToInt32(gridModel.FormValues["reorderlevel"][row]);
             var discontinued = Convert.ToBoolean(gridModel.FormValues["discontinued"][row]);

             if (discontinued && reorderLevel > 0)
             {
                 gridModel.ModifiedRows[row].InError = true;
             }
         }

         if (gridModel.ModifiedRows.Any(r => r.Value.InError))
         {
             gridModel.Message = "Re-order level must be zero for discontinued products";
             return false;
         }

         return true;
     }
     public void Initialisation(GridModel gridModel)
     {
     }

     public void TransformDataTable(GridModel gridModel)
     {
     }
 }
```

#### Initialisation 

The **Initialisation** method can be used to make runtime changes to the initialisaton of the grid control just after the default initialisation.

#### TransformDataTable

The **TransformDataTable** method can be used to modify the DataTable after it has been loaded with data from the data source. This can be removal of certain rows or columns based on certain conditions or the modification, re-formatting or cleaning of column values.

In the following example the **TransformDataTable** method is used to re-configure the data in the [Bathing Water Quality spreadsheet](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fassets.publishing.service.gov.uk%2Fmedia%2F69205a9da0e0fb4c2936ab72%2FEMBARGOED_EA_National_Bathing_Waters_Classification_Results_2025.ods&wdOrigin=BROWSELINK) for suitability for presentation in the grid control 

```c#
...
var bathingStatsGrid = new GridModel(DataSourceType.Excel, "https://assets.publishing.service.gov.uk/media/69205a9da0e0fb4c2936ab72/EMBARGOED_EA_National_Bathing_Waters_Classification_Results_2025.ods");
bathingStatsGrid.SheetName = "Class_Results";
bathingStatsGrid.CustomisationPlugin = typeof(BathingWatersPlugin);
...
```
```c#
public class BathingWatersPlugin : ICustomGridPlugin
{
    public bool ValidateUpdate(GridModel gridModel)
    {
        throw new NotImplementedException();
    }
    public void Initialisation(GridModel gridModel)
    {
    }
    public void TransformDataTable(GridModel gridModel)
    {
        DataTable dataTable = gridModel.Data;

        switch (gridModel.SheetName)
        {
            case "Class_Results":
                ConfigureClassResults(gridModel, dataTable);
                break;
            case "Class_Comms":
                ConfigureClassComms(gridModel, dataTable);
                break;
            default:
                ConfigureClassSummary(gridModel, dataTable);
                break;
        }

        dataTable.Rows.RemoveAt(0);
        gridModel.Columns.First().Visible = false;
        gridModel.Columns.Last().Visible = false;
        while (dataTable.Rows.Count > 0)
        {
            DataRow dataRow = dataTable.Rows.Cast<DataRow>().Last();
            if (dataRow[1] != DBNull.Value && string.IsNullOrEmpty(dataRow.ItemArray[1]?.ToString()) == false)
            {
                break;
            }
            dataTable.Rows.Remove(dataRow);
        }

        switch (gridModel.SheetName)
        {
            case "Class_Summary":
                foreach (DataRow dataRow in dataTable.Rows)
                {
                    foreach (DataColumn dataColumn in dataTable.Columns)
                    {
                        var strValue = dataRow[dataColumn]?.ToString() ?? string.Empty;
                        if (strValue.EndsWith("%"))
                        {
                            dataRow[dataColumn] = (Double.Parse(strValue.Replace("%", string.Empty)) / 100).ToString();
                        }
                    }
                }
                foreach (DataColumn dataColumn in dataTable.Columns.Cast<DataColumn>().Skip(2).ToList())
                {
                    dataTable.UpdateColumnDataType(dataColumn, typeof(double));
                }
                break;
            default:
                break;
        }
    }

    private void DeleteUpToHeadings(string heading, DataTable dataTable)
    {
        foreach (DataRow dataRow in dataTable.Rows)
        {
            if (dataRow.ItemArray[1]?.ToString() == heading)
            {
                break;
            }
            dataRow.Delete();
        }

        dataTable.AcceptChanges();
    }

    private void ConfigureClassSummary(GridModel gridModel, DataTable dataTable)
    {
        DeleteUpToHeadings("EA Areas", dataTable);
        for (int c = 0; c < gridModel.Columns.Count(); c++)
        {
            GridColumn gridColumn = gridModel.Columns.ToList()[c];
            gridColumn.Label = dataTable.Rows[0][c]?.ToString() ?? string.Empty;

            if (c > 1)
            {
                gridColumn.UserDataType = typeof(double).Name;
            }
            if (gridColumn.Label.Contains("%"))
            {
                gridColumn.Format = "p";
            }

            if (gridColumn.Label.StartsWith("Excellent"))
            {
                gridColumn.Style = "background-color:skyblue";
            }
            if (gridColumn.Label.StartsWith("Good"))
            {
                gridColumn.Style = "background-color:palegreen";
            }
            if (gridColumn.Label.StartsWith("Sufficient"))
            {
                gridColumn.Style = "background-color:gold";
            }
            if (gridColumn.Label.StartsWith("Poor"))
            {
                gridColumn.Style = "background-color:salmon";
            }
        }
            
        foreach (int i in Enumerable.Range(0, 3))
        {
            dataTable.Rows.RemoveAt(dataTable.Rows.Count - 1);
        }
    }

    private void ConfigureClassResults(GridModel gridModel, DataTable dataTable)
    {
        DeleteUpToHeadings("Bathing Water Reference", dataTable);

        for (int c = 0; c < gridModel.Columns.Count(); c++)
        {
            GridColumn gridColumn = gridModel.Columns.ToList()[c];
            gridColumn.Label = dataTable.Rows[0][c]?.ToString() ?? string.Empty;

            if (gridColumn.Label == "2025 Classification")
            {
                gridColumn.Filter = DbNetSuiteCore.Enums.FilterType.Distinct;
            }
        }
    }

    private void ConfigureClassComms(GridModel gridModel, DataTable dataTable)
    {
        DeleteUpToHeadings("EA Area", dataTable);
        for (int c = 0; c < gridModel.Columns.Count(); c++)
        {
            GridColumn gridColumn = gridModel.Columns.ToList()[c];
            gridColumn.Label = dataTable.Rows[0][c]?.ToString() ?? string.Empty;
            gridColumn.Filter = DbNetSuiteCore.Enums.FilterType.Distinct;
        }
    }
}
```
### ICustomFormPlugin

```c#
namespace DbNetSuiteCore.Plugins.Interfaces
{
    public interface ICustomFormPlugin
    {
        public bool ValidateUpdate(FormModel formMode);
        public bool ValidateDelete(FormModel formMode);
        public bool ValidateInsert(FormModel formMode);
        public void Initialisation(FormModel formMode);
        public void CustomCommit(FormModel formMode);
    }
}
```
The **ICustomFormPlugin** plugin allows you to apply custom behaviour to the form control at particular points in the workflow of the form control using a number of custom methods. All interface methods must be implemented by the plugin and any not required can either be empty, return a default value or throw a **NotImplementedException** exception (which will be ignored)

#### ValidateUpdate
The **ValidateUpdate** method

