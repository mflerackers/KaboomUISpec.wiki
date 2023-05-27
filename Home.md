# Controls
## Common
Components
* focus: Only one entity can have this component. Obtained by being clicked or activated in tab order.
* pressed: When the mouse is being held down on the control, or the enter key is held down and this control has the focus component.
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
Lays its children out in a row.
# Column
Lays its children out in a column.
# Grid
Lays its children out in a grid.
# Flex
Lays its children out to fit within a certain width.