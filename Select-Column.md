The constructors for the SelectColumn object pass in the minimal information required in order to be able to render a select column.

The constructor takes a single argument which is the name of the column in the data source

```cs
...
new SelectColumn("customer_id")
...
// If more than one table/view is selected and the same column name appears more than once it can be qualified by prefixing with the table/view name
new SelectColumn("customer.customer_id")
...
// If a column name contains a space it should be delimited by using the appropriate database delimiter characters
new SelectColumn("[Customer ID]"),
...
// Columns can also be combined using the syntax appropriate for the database
new SelectColumn("coalesce(Address,'') || ', ' || coalesce(City,'')"),
...
// For MongoDB only you can use the dot notation to navigate the JSON heirarchy 
new SelectColumn("tomatoes.viewer.rating")
...
// For the FileSystem data source use the only you can use the FileSystemColumn enum for a pre-defined list of column names 
new SelectColumn(FileSystemColumn.Name.ToString())
...
```