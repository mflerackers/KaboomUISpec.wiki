[Sample implementation](https://kaboomui.mflerackers.repl.co/)

# TODO
* Visuals. Currently addButton will add an entity with a control component of type button and a rect with as children a sprite and a text. Different games will need a different look. While it is possible to just use the control component and implement your own addButton function, there might be a cleaner way. An example would be to have a theme object consisting of methods which return a list of components forming the visual entity. The theme would be passed as an optional parameter to addButton. See the discussion for themes [here](Theme).
* Additional layout algorithms. Allow a Custom type as well as a function parameter which does the specific custom layout.
* GroupBox. Drawing a border and a label with an optional control to collapse/expand the group.
* Recursion. Have a layout set width and height of itself after laying out its children. This way it can be inserted inside another layout entity. For example a column of group boxes.
* Bidirectional negotiation. Using min/max/preferred sizes.
* Resizing support. Needs [follow flags](https://www.haiku-os.org/documents/dev/laying_it_all_out_part_1) or a [Cassowary](https://github.com/lume/kiwi) constraint system.

# Controls
Controls are internally implemented using a Control component which implements all individual controls. This is because it makes sure that only one such component can be added.
```ts
enum ControlType {
  Button,
  CheckBox,
  Radiobutton
}

function control(type:ControlType, {group:string="", checked:boolean=false} = {})
```
## Common
### Tags
* focus: Only one entity can have this tag. Obtained by being clicked or activated in tab order.
* canfocus: Entities with this tag can be focused in tab order.
* pressed: When the mouse is being held down on the control, or the enter key is held down and this control has the focus tag.
### Triggers
* pressed: Fired when the control is pressed.
* released: Fired when the control is released.
* focus: Fired when the control receives the focus.
* blur: Fired when the control loses the focus.
* action: Fired when the control is clicked or activated using the enter key while it has the focus.
## Button
```js
function addButton(label, {position:Vec2=vec2()}={})
```
## CheckBox
```js
function addCheckBox(label, {position:Vec2=vec2()}={})
```
### Tags
* checked: Present if the checkbox is checked.
### Triggers
* checked: Fired when the control is checked or unchecked.
## RadioButton
```js
function addRadioButton(label, group, {position:Vec2=vec2()}={})
```
### Tags
* checked: Present if the radiobutton is checked. Exclusive, only one radiobutton in the group can have this component.
### Triggers
* checked: Fired when the control is checked or unchecked.

# Layout
A layout assigns positions to controls, as well as any other entity which has both width and height (like a sprite or text for example), according to the chosen layout algorithm.
Layouts are internally implemented using a Layout component which implements all individual layouts. This is because it makes sure that only one such component can be added.
```ts
enum LayoutType {
  Row,
  Column,
  Grid,
  Flex
}

function layout(type:LayoutType, { padding:number|Vec2 = 0, spacing:number|Vec2 = 0, columns:number = 2, maxWidth:number = Infinity } = {})
```
## Row
Lays its children out in a row. At the start and end, padding pixels are added. Between controls, spacing pixels are added.
```js
function addRow(padding:number|Vec2, spacing:number)
```
## Column
Lays its children out in a column. At the start and end, padding pixels are added. Between controls, spacing pixels are added.
```js
function addColumn(padding:number|Vec2, spacing:number)
```
## Grid
Lays its children out in a grid. At the start and end, padding pixels are added. Between controls, spacing pixels are added. A grid lays out controls horizontally until it reaches the set amount of columns, then it starts a new row beneath. Controls are aligned to the column they belong to. The height of a row is determined by the control with the largest height.
```js
function addGrid(padding:number|Vec2, spacing:number|Vec2, columns:number)
```
## Flex
Lays its children out to fit within a certain width. At the start and end, padding pixels are added. Between controls, spacing pixels are added. A flex layout lays out controls horizontally until it reaches the set maxWidth, then it starts a new row beneath. The height of a row is determined by the control with the largest height.
```js
function addFlex(padding:number|Vec2, spacing:number|Vec2, maxWidth:number)
```