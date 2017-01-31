## Definition

Computed values are formulas from which a cell value is derived. A single formula can be shared by multiple cells. 

## Abstract

Hypergrid cell data can be raw data values _or_ computed values.

Hypergrid supports computed cells and columns through the use of _calculators_ which are JavaScript functions:

* When a cell value is a function, the function is executed to get the display value.
* When a column's `calculator` property is set to a function, the function is executed for every cell in the column to get the display values.

## Calculators

Hypergrid calculators are simply JavaScript function objects.

The calling signature for a calculator function is:

```javascript
function calcAge(dataRow, columnName) { ... }
```

`dataRow` is a hash of column values returned by the data model's `getRow()` method. For the standard JSON data model, this is simply a reference to the existing the data row object. For other data models, see advice below under [_Alternate data models_](#alternate-data-models).

`columnName` is the hash key for the column in which the current cell resides.

An example calculator might be:

```javascript
function BMI(dataRow, columnName) {
    return dataRow.weight / Math.pow(dataRow.height, 2);
}
```

## Referencing calculators

Hypergrid supports both cell and column calculators.

### Cell calculators

Replace a cell _value_ with a reference to a calculator function:

```javascript
grid.setValue(gridColumn, gridRow, BMI); // grid coordinates
```

(FYI: The above example uses grid coordinates. This is not the only way to set a cell value. For example, `grid.behavior.dataModel.setValue` accepts data coordinates. You can also call the grid method with a `CellEvent` object in place of the two coordinates. CellEvent objects have various methods for for accessing the various other coordinate systems.)

### Column calculators

Define a column's `calculator` _property_ with a reference to a calculator function. This affects all cells in the column.

Note that the `calculator` property is an exception to the usual property pattern described in the [*_Properties_*](Properties) wiki. The `calculator` property is one of several column-only properties which cannot be defined directly on a cell properties object or the grid properties object.

#### Utilizing the underlying cell values

Because the cells in such a computed column retain their underlying values, these values are available to the calculator's formula. (This is not the case for a cell calculator, which take the place of the cell value.)

#### Overriding the computed column calculator

This does however raise the question, How do we override the column calculator for a specific cell in a computed column? The answer is that computed cells have priority over computed columns. Therefore, to override the column calculator for a specific cell, give it a calculator of its own.

## Serialization strategies

In general properties are string values to facilitate serialization for loading and saving via a stringified format such as JSON. For performance reasons, `calculator` functions are created on load and collapsed on save.

To facilitate code normalization and avoid creating many copies of the same function, we encourage persisting the property as "registered" calculator names rather than stringified functions. On load, the calculator name is looked up in the registry and set to a (shared) function reference; on save the reference is located in the registry and the associated key is saved to the property.

Thus, stringified functions can be persisted directly in a cell value in the data JSON object; or in a column's `calculator` property in a meta-data JSON object; or in a function registry JSON object. To help expand (create) functions from their stringified representations, Hypergrid includes a `toFunction` function (`fin-hypergrid/src/lib/toFunction`). This function will automatically be invoked when setting a column's `calculator` property, when the setter's R-value is a string. (R-values that are already functions are just passed through.)

## Alternate data models

When you have a data model that is not row-oriented (does not have data row objects already formed), we suggest for performance reasons that rather than constructing such a hash on every call to `getRow()` which would be prohibitively expensive, especially for data sets with large amounts (hundreds) of columns, that an object with getters for each field be returned instead. For example, if you have such an alternate data source (let's call it `YourAlternateDataSource`), your `getRow()` method might work something like this:

```javascript
// NOTE: This is untested code.

YourAlternateDataSource.prototype.setFields(fields) {
    . . .
   row = new Row(fields);
};

DataSourceColumn.prototype.getRow(rowIndex) {
    row.rowIndex = rowIndex;
    return row;
}

function Row(fields) {
    this.rowIndex = 0;
    fields.forEach(function(fieldName, columnIndex) {
        Object.defineProperty(Row.prototype, fieldName, {
            get: function() {
                return column[columnIndex][this.rowIndex];
            }
        });
    });
}
```