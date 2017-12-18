### Introduction

_Metadata_ is defined as information about other data. In Hypergrid, metadata refers to properties that help display the actual grid data.

Row and cell properties are row-specific and parallel the row data (as "row metadata" or simply "metadata") and include the usual Hypergrid properties things as color, alignment, cell dimensions, padding, what formatter and/or cell renderer to use, _etc._

Row metadata can be stored in the data rows themselves or in a separate parallel data structure. Storing it with the data rows makes it especially convenient to persist the metadata along with the actual row data.

Metadata is stored either:
* with the data itself, persisted to the back end
* in a temporary parallel array, lost when the application is closed

Persisted metadata is handled by the data source when it implements `getRowMetaData` and `setRowMetaData`. Otherwise, the fallbacks for these methods store the metadata temporarily in a parallel array.

Persisted metadata has advantages, such as for frequently changing rows and cells and/or when the application does not necessarily know what rows and cells need decorating.

> Note: In Hypergrid's properties hierarchy, the grid props come first, followed by column props which override the grid props for their own columns only. Row props in turn override column props; and finally cell props override row props. The present discussion about row metadata is limited to the last two levels of the hierarchy only, row and cell props, because these, as stated above, are row-specific.

### The previous implementation of metadata

The previous implementation was a hack implemented by Hypergrid, using `getRow().__META` for the hash of column properties objects (keyed by column name) and `getRow().__ROW` for row properties.

This document describes a formal but simple extension to the data source interface, two new methods that data sources can implement to support persisted metadata. The details of the implementation are hidden from Hypergrid. If the data source does not implement the new interface, Hypergrid falls back to transient (non-persisted) storage of row and cell properties.

> NOTE: Hypergrid currently only supports one row property, `height`, although #648 provides for generalized row properties. It needs to be tested for performance, however, before it can be merged.

### New metadata methods

This PR  introduces two new data source methods, `setRowMetadata` and `getRowMetadata`, which set and get a single metadata object. This change does several things:

1. Defines a single metadata object. (Previously we had two separate metadata objects for row and cell properties.)
2. Formalizes metadata access without the use of `getRow()`.
3. Hides the implementation details from Hypergrid by encapsulating metadata access inside the data source.

It is now up to the data source how to store the metadata. (Although the new local data source, `datasaur-local`, actually uses the same `dataRow.__META` property as before for what is essentially the same hash of column properties objects.)

### Metadata examples

The following examples show how we are no longer dependent on `getRow()` or `__META`.

These examples are for illustrative purposes only. In practice, developers access cell properties with the various set/getCelProperties functions in Behavior.js and Column.js. To access the `height` row property, use set/getRowHeight. (#648, if/when approved defines various set/getRowProperties methods for general row properties.)

##### `setRowMetadata(rowIndex, metadataObject)`
Sets metadata object destructively, overwriting any existing metadata object:
```js
dataSource.setRowMetadata(99, { null: 30, lastName: { color: 'red' } });
```
Omitting the second parameter deletes the metadata:
```js
dataSource.setRowMetadata(99); // deletes row 99's metadata
```

#### `getRowMetadata(rowIndex, newMetadataObject)`
Gets existing metadata object else create it, non-destructively specify font color for a cell preserving any other existing cell properties objects, and specify height for the row:
```js
var props = dataSource.getRowMetadata(99) || dataSource.setRowMetadata(99, {});
(props.lastName = props.lastName || {}).color = 'red';
(props.null = props.null || {}).height = 30;
```
The first line in the preceding example can be simplified by providing a second parameter to `getRowMetadata` which embeds the new object, guaranteeing an object is returned without an additional conditional call to `setRowMetadata`:
```js
var props = dataSource.getRowMetadata(99, {});
```

### Fallbacks for metadata methods

If these methods are unimplemented in the data source, Hypergrid's fallbacks for these methods warehouse the metadata in a parallel array (which would have to be saved and reloaded separately to persist the row and cell properties).

### Data structure change for row properties object

To conform to the "single metadata object" concept, this PR makes the row properties object just another metadata property (though still named `__ROW`). This means that while cell properties is a backwards-compatible data structure, row properties is not. The row properties object has been moved to inside the metadata object (`dataRow.__META.__ROW`). The previous definition of row properties (`dataRow.__ROW`) is now undefined.

This is a breaking change. Not terrible as the chances are there are few if any apps out there actually dependent on this data structure for row height. Although I realize we could have avoided the change by coding `getRowMetadata` to return it inside a single metadata object even if it wasn't actually stored that way, this would have meant building a metadata object on every call and because it's called so frequently (in the low-level loop for cell rendering), this definitely would have impacted performance. Therefore I believe it is worth the change.
