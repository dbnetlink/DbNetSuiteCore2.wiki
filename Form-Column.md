#Form Column

## Constructor
The constructors for the FormColumn object pass in the minimal information required in order to be able to render a form control.

The first form of the constructor can be invoked with a single argument which is the name of the column.
```c#
...
new FormColumn("customer_id")
...
// If more than one table/view is selected and the same column name appears more than once it can be qualified by prefixing with the table/view name
new FormColumn("customer.customer_id")
...
// If a column name contains a space it should be delimited by using the appropriate database delimiter characters
new FormColumn("[Customer ID]"),
...
// For MongoDB only you can use the dot notation to navigate the JSON heirarchy 
new FormColumn("tomatoes.viewer.rating")
...
```
When supplying the column name only the control generates a label based on the column name. If you want to specify the column table you can pass it as the second argument to the constructor
```c#
...
new FormColumn("customer_id", "Customer No.")
...
```
If you want hide the database column name from inspection of the client-side code you can supply a column name alias as a 3rd argument by which you can reference the column in any client-side scripting events
```c#
new FormColumn("customer_id", "Customer No.", "CustID")
...
new FormColumn("ProductName", "Name", "ProdName")
```