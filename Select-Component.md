The Select component is a data selection component that makes it easy to select an item of information from different data sources in a list format. The component is based on the HTML <select> element and can be configured to be searchable, to group data and link together.

For example, take this nesting of linked select components to create a series of dependent drop-down selections

<img alt="image" height="200px" src="https://github.com/user-attachments/assets/a26073ea-a4f9-448d-b2c5-f86955d98755" />

Which was created using the following lines of code

```razor
@{
    var citySelect = new SelectModel("cities") { Caption = "City", Searchable = true };
    citySelect.Columns = new List<SelectColumn>
    {
        new SelectColumn("id") {PrimaryKey = true },
        new SelectColumn("name"),
        new SelectColumn("state_id") { ForeignKey = true }
    };

    var stateSelect = new SelectModel("cities") { Caption = "State", Distinct = true };
    stateSelect.Columns = new List<SelectColumn>
    {
        new SelectColumn("state_id") {PrimaryKey = true },
        new SelectColumn("state_name"),
        new SelectColumn("country_id") { ForeignKey = true}
    };
    stateSelect.LinkedControl = citySelect;

    var countrySelect = new SelectModel(DataSourceType.SQLite, "DbNetSuiteCore(sqlite)", "cities") { Caption = "Country", Distinct = true };
    countrySelect.Columns = new List<SelectColumn>
    {
        new SelectColumn("country_id") {PrimaryKey = true },
        new SelectColumn("country_name")
    };
    countrySelect.LinkedControl = stateSelect;
}
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(countrySelect))
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(stateSelect))
@(await new DbNetSuiteCore.SelectControl(HttpContext).Render(citySelect))
```
Creating select components requires the configuration of 2 types of object, the SelectModel and the SelectColumn