The client-side API allows client-side JavaScript code to interact with the client-side Form component after it has been rendered in the page and gives an opportunity to customise the UI and behaviour of the form control. In most case the client-side API is integrated via methods invoke via the Form model [ClientEvents](https://github.com/v1/docs/formmodel-events) property

## Form Control
The form control is a client-side object that encapulates the client-side code and is created for each instance of a form on a page. All client-side event handlers are passed a reference to this object as the first parameter

## Properties
### parentControl
Returns a reference to the parent control of a child linked control.
```ts
parentControl: ComponentControl 
```
### childControls
Returns an object containing references to any linked child controls keyed on ID of the controls
```ts
childControls: Dictionary<ComponentControl>
```
## Methods
### formControl
Returns a a reference to the HTML form input, select or textarea control for the supplied column name.
```ts
formControl(columnName): HTMLElement | null
```
#### Parameters

* columnName - the name of the column

### formControlValue
Returns the current value of the HTML form input, select or textarea control for the supplied column name.
```ts
formControlValue(columnName: string):string|boolean|null
```
#### Parameters
* columnName - the name of the column
```cs
...
productForm.ClientEvents[FormClientEvent.ValidateUpdate] = "validateReOrderLevel";
productForm.ClientEvents[FormClientEvent.ValidateDelete] = "validateDelete";
...
```
```js
function validateReOrderLevel(formControl, args) {
    if (formControl.formControlValue("discontinued") && formControl.formControlValue("ReorderLevel") > 0) {
        formControl.highlightError("discontinued");
        formControl.highlightError("ReorderLevel");
        args.message = `Re-order level must be zero for discontinued products`;
    }
}

function validateDelete(formControl, args) {
    if (formControl.formControlDbValue("discontinued") == false) {
        formControl.highlightError("discontinued");
        args.message = `Only discontinued products can be deleted`;
    }
}
```
### formControlDbValue
Returns the current database value of a column for the supplied column name.
```ts
formControlDbValue(columnName: string): string|boolean|null
#### Parameters
```
* columnName - the name of the column

### highlightError
Highlights the form control for the supplied column name as being in error.
```ts
highlightError(columnName: string)
#### Parameters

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
### setCaption
Sets the Caption content for the form component. The [Caption](https://github.com/v1/docs/formmodel-properties#caption-string) property must be given an initial value when configured.
```cs
...
customerForm.Caption = "Customers";
...
```
```ts
setCaption(text: string)
```
#### Parameters

* text - the caption text