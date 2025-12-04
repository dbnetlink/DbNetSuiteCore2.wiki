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

