# Controls
## Common
### Tags
* focus: Only one entity can have this tag. Obtained by being clicked or activated in tab order.
* canfocus: Entities with this tag can be focused in tab order.
* pressed: When the mouse is being held down on the control, or the enter key is held down and this control has the focus tag.
### Triggers
* pressed
* released
* focus
* blur
* action
## Button
```js
addButton(label, {position})
```
## CheckBox
```js
addCheckBox(label, {position})
```
Components
* checked: Present if the checkbox is checked.
# RadioButton
```js
addRadioButton(label, group, {position})
```
* checked: Present if the radiobutton is checked. Exclusive, only one radiobutton in the group can have this component.

## Layout
# Row
Lays its children out in a row. At the start and end, padding pixels are added. Between controls, spacing pixels are added.
```js
addRow(padding:number|vec2, spacing:number)
```
# Column
Lays its children out in a column. At the start and end, padding pixels are added. Between controls, spacing pixels are added.
```js
addColumn(padding:number|vec2, spacing:number)
```
# Grid
Lays its children out in a grid. At the start and end, padding pixels are added. Between controls, spacing pixels are added.
```js
addColumn(padding:number|vec2, spacing:number|vec2)
```
# Flex
Lays its children out to fit within a certain width. At the start and end, padding pixels are added. Between controls, spacing pixels are added.
```js
addColumn(padding:number|vec2, spacing:number|vec2)
```