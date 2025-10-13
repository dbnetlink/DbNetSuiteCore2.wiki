The client-side API allows client-side JavaScript code to interact with the client-side Select component after it has been rendered in the page and gives an opportunity to customise the UI and behaviour of the grid control. In most case the client-side API is integrated via methods invoke via the Select model [ClientEvents](select-model#clientevents) property

## Select Control
The select control is a client-side object that encapulates the client-side code and is created for each instance of a select on a page. All client-side event handlers are passed a reference to this object as the first parameter

## Properties
select
Returns a reference to the HTML Select element

select: HTMLSelectElement
parentControl
Returns a reference to the parent control of a child linked control.

parentControl: ComponentControl 
childControls
Returns an object containing references to any linked child controls keyed on ID of the controls

childControls: Dictionary<ComponentControl>
...
citySelect.ClientEvents[SelectClientEvent.OptionSelected] = "showSelectedCity";
...
function showSelectedCity(selectControl, args)
{
    for (var id in selectControl.parentControl.parentControl.childControls) { 
        alert(selectControl.parentControl.parentControl.childControls[id].select.selectedOptions[0].text)
    }

    for (var id in selectControl.parentControl.childControls) {
        alert(selectControl.parentControl.childControls[id].select.selectedOptions[0].text)
    }
}
## Methods
set[Caption](https://github.com/v1/docs/selectmodel-properties#caption)
Sets the Caption content for the grid component. The [Caption](https://github.com/v1/docs/selectmodel-properties#caption) property must be given an initial value when configured.

setCaption(text: string)
Parameters

text - the caption text

...
stateSelect.LinkedControl = citySelect;
stateSelect.ClientEvents[SelectClientEvent.OptionsLoaded] = "setStateCaption";

countrySelect.LinkedControl = stateSelect;
citySelect.ClientEvents[SelectClientEvent.OptionsLoaded] = "setCityCaption";
...
function setStateCaption(selectControl, args) { 
    selectControl.setCaption(`State (${selectControl.parentControl.select.selectedOptions[0].text})`);
}
function setCityCaption(selectControl, args) {
    selectControl.setCaption(`City (${selectControl.parentControl.select.selectedOptions[0].text})`);
}