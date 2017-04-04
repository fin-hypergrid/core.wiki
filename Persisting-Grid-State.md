**\[This wiki page is under construction.\]**

This wiki discusses what is meant by _grid state_ and how to "persist" (load and save) it.

### What is grid state?

Collectively, all the `properties` objects discussed in [Grid Properties](https://github.com/openfin/fin-hypergrid/wiki/Grid-Properties) describe the state of the grid.

### What is a state object?

A single object that contains references to all these `properties` objects is called a "grid state object." 

Hypergrid's `saveState` produces just such an object as output, while the `loadState` method accepts the same sort of object as input. These methods are useful for "persisting state" to a server and reloading it again in the future.

These two methods operate on a state object that looks very much like the grid `properties` object — except with the following additional properties:

* `columns` - column properties objects
* `cells` - cell properties objects
* `rows` - row properties objects (limited usefulness; see caveats)
* `calculators` - a registry of computed column functions

In addition, the following dynamic properties are of particular interest:
* `calculator` - a versatile column-only property, works in conjunction with the `calculators` registry
* `subgrids` - ordered list of subgrids (with options); requires subgrids to have been previously registered
* `columnIndexes`
* `columnNames`

#### `columns`

```javascript
var state = {
    ...
    columns: {
        height: {
            halign: 'right',
            format: 'foot'
        },
        income: {
            halign: 'right',
            strikeThrough: true,
            format: 'pounds'
        },
    },
    ...
};

```

#### `cells`

```javascript
var state = {
    ...
    cells: {
        data: {
            16: {
                height: {
                    font: '10pt Tahoma',
                    color: 'lightblue',
                    backgroundColor: 'red',
                    halign: 'left',
                    reapplyCellProperties: true
                },
                ... // addition columns in the 17th data row would go here
            },
            ... // additional rows in the data subgrid would go here
        },
        ... // additional subgrids would go here
    },
    ...
};
```

#### `rows`

```javascript
var state = {
    ...
    rows: {
        header: {
            0: {
                height: 40 //height is the only implemented row property
            },
            ... // additional rows in the data subgrid would go here
        },
        ... // additional subgrids would go here
    },
    ...
};
```

#### `calculators`

```javascript
var state = {
    ...
    ...
};
```

#### `calculator`

```javascript
var state = {
    ...
    ...
};
```

#### `subgrids`

```javascript
var state = {
    ...
    ...
};
```

#### `columnIndexes` and `columnNames`

```javascript
var state = {
    ...
    ...
};
```

