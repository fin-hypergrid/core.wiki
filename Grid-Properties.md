Hypergrid maintains a set of `properties` objects, arranged in a hierarchy.

> **Advisory:** Before continuing, the reader should have a firm grasp of JavaScript's system of [prototypal inheritance](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain), specifically [as pertains to plain objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain#With_Object.create): How the prototype chain works at a basic level with plain objects (_i.e.,_ without regard to object constructors and methods) and what it means for an object to have been _extended from_ another object.

Given a grid instance, `var grid = New Hypergrid`:

1. **`Hypegrid.defaults`** (synonym: `Hypergrid.properties`): At the root of the properties hierarchy is the `defaults` object, common to all grid instances, containing the default definitions for all the properties of all of the following descending objects. The defaults layer can also be thought of as a _global theme,_ affecting all grid instances on the page. (In fact applying a global theme actually merely overwrites properties in this layer. See the [Themes](https://github.com/fin-hypergrid/core/wiki/Themes) wiki for details.)
2. **`grid.theme`**  Each grid instance starts with it's own `theme` layer, which is where skin adjustments are applied.
3. **`grid.properties`** Each grid instance continues with this `properties` layer, which contains the grid's "own" properties, including its dynamic grid property setters/getters.
4. **`column.properties`** Each column object has its own `properties` object, extended from `grid.properties`.
5. **`cell.properties`** Each cell may _potentially_ have its own `properties` object, extended from the cell's `column.properties` object. Cell properties objects differ from the other properties objects, however, in that they are only created as needed. See [_Accessing cell properties_](#accessing-cell-properties) below for more info.

The hierarchy effects a cascade, which is to say that the each cell of the grid is rendered according to the "sum" of each of the layers described above.

For example, consider a specific property, `color`. This property accepts a [CSS color spec](https://developer.mozilla.org/en-US/docs/Web/CSS/color) for rendering text. To set the text color for the entire grid (_i.e.,_ all cells of all columns) to red, simply set it on the grid properties object:
```javascript
grid.properties.color = 'red';
```

To set only one column to red, set it on the column properties object:
```javascript
var column = grid.behavior.getColumn(3);
column.properties.color = 'red';
```

To set _all but one_ column to red:
```javascript
grid.properties.color = 'red';
var column = grid.behavior.getColumn(3);
column.properties.color = grid.theme.color;
```

To set a particular cell to red, set it on the cell properties object:
```javascript
grid.behavior.setCellProperty(99, 3, 'color', 'red');
```
which sets the color of only the cell on the 100th row in column 3 to red. Be careful when using the row index, which is subject to change if rows are added or deleted above it!

#### Dynamic Grid Properties

It is also possible to control grid properties programmatically. See [_Dynamic Grid Properties_](https://github.com/fin-hypergrid/core/wiki/Dynamic-Grid-Properties) for more information. 

#### Accessing cell properties

Accessing cell properties is not as straight-forward as accessing column and grid properties because cell properties objects are only created as needed. This is because Hypergrid does not model individual cells; there are no ~~`cell`~~ objects so you cannot simply say ~~`cell.properties`~~.

Rather, individual cell properties are accessed via the various `getCellProperty()` and `setCellProperty()` methods, which is the recommended approach. (See above example.)

That said, if you prefer to work with a cell properties object directly, you can call `getCellProperties()`. However, if the cell does not have a properties object, this method will return its column's properties object instead, which is fine if you only intend to reference properties read-only. But if you wish to add a new property to a cell properties object, you must call `addCellProperties()` instead. If the cell had no properties object before, it will create an empty one and `Object.assign` new new properties to it. Both of the following do the same thing:
```javascript
var column = grid.behavior.getColumn(3);
column.setCellProperty(99, 'color', 'red');

var cellProps = grid.behavior.addCellProperties(99, 3, { color: 'red' });
```
Only call this method when you intend to create a new cell property because otherwise you will end up littering your grid with empty cell properties objects which will eventually fill memory and are also non-performant.

Finally, to attach an entire properties object to a cell, you can call `setCellProperties()`:
```javascript
grid.behavior.setCellProperties(99, 3, { color: 'red' });
```

#### `CellEvent` objects

`CellEvent` objects are used extensively internally. These objects are created when cells are laid out for rendering. They contain many internal properties (mostly getters, actually) as well as access to the cell's `properties` object similar to the above. See the _Working with CellEvent objects_ wiki for more information.
