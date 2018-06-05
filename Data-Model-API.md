# Hypergrid 3 Data Model API

Hypergrid 3 data models have a minimal _required interface,_ as outlined below.

## TL;DR
The minimum interface is an object with three methods, `getRowCount()`, `getSchema()`, and `getValue(x, y)`.

## Interface
Data model interface requirements fall into the following categories
* Required API methods
* Optional API methods with default implementations
* Optional API without default implementations
* Proposed API
* Utility methods
* Error object

### Required API methods

These methods are required to be implemented by all data models:

_Click the links for API details:_
* [`getRowCount`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getRowCount)
* [`getSchema`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getSchema)
* [`getValue`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getValue)

### Optional API methods with default implementations

The following API methods are optional. When the data model an application is using does not implement these natively, the applicaiton can implement them in a subclass of that data model.

Failing this, Hypergrid injects "fallbacks" (default implementations) into the data model for all missing methods. Some of these merely fail silently, but most do something useful (though not necessarily smart or efficient).

Another option for the application is to override these injected default implementations at run-time by assigning new definitions. This is functionally equivalent to subclassing the data model (as recommended above). That approach, however, can sometimes feel a bit heavy when, for example, the need is to override just a single method (such as `getCell`).

_Click the links for API details:_
* [`apply`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#apply) _(default implementation fails silently)_
* [`click`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#click) _(default implementation fails silently)_
* [`getCell`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getCell) _(overridable)_
* [`getCellEditorAt`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getCellEditorAt) _(overridable)_
* [`getColumnCount`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getColumnCount)
* [`getData`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getData)
* [`getMetadataStore`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getMetadataStore)
* [`getRowIndex`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getRowIndex)
* [`getRow`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getRow)
* [`getRowMetadata`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#getRowMetadata)
* [`isDrillDown`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#isDrillDown) _(default implementation fails silently)_
* [`setMetadataStore`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#setMetadataStore)
* [`setRowMetadata`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#setRowMetadata)

Although all methods are technically overridable, the two labeled as such above, `getCell` and `getCellEditorAt`, are rarely implemented in a data model and are more typically overridden at run-time. These are hooks called by Hypergrid at cell render time and cell edit time, respectively. The concerns of these methods have much less to do with the data model than they have to do with application logic. Nevertheless, they are historically situated on the data model, and are called with the data model as their execution context.

### Optional API without default implementations

The following API methods are optional. Hypergrid does _not_ inject fallbacks for these. They are only called by Hypergrid under certain circumstances, as noted below.

#### Optional API called conditionally

If your application wants to call the following methods directly, you must implement them.

_Click the links for API details:_
* [`setData`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#setData)<br>
    Called by Hypergrid when the application specifies the `data` option.*
* [`setSchema`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#setSchema)<br>
    Called by Hypergrid when the application specifies the `schema` option.* (Invoking the `behavior.schema` setter also calls `setSchema`.)
* [`setValue`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#setValue)<br>
    Called by Hypergrid when the user edits a cell. To prevent Hypergrid from calling this method, make all cells non-editable ([`grid.properties.editable = false`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/module-defaults.html#editable)).

_\* These options are accepted by the `Hypergrid()` constructor, `grid.setData()`, and `behavior.setData()`._

### Optional Lazy loading API

The following API methods implement lazy loading and are optional. For performance reasons, to avoid computing the calling arguments, Hypergrid checks for implementation before calling these.

* [`fetchData`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#fetchData)<br>
    Called by Hypergrid when implemented with a list of cell regions required by the next render and a callback to tell Hypergrid when the data has arrived.
* [`gotData`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#gotData)<br>
    Called by Hypergrid when implemented with a list of cell regions required by the next render. Checks to see if the requested data are available. This method is needed because due to latency issues, fetches may overlap, finishing in a different order in which they were called.

### Supplemental API
The following API methods add/remove/modify rows. These methods are not called by Hypergrid. This API is therefore just a suggestion.
_Click the links for proposed API details:_
* [`addRow`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#addRow)
* [`delRow`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#delRow)
* [`setRow`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#setRow)

### Utility methods

* [`install`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#install)
* [`addListener`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#addListener)
* [`removeListener`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#removeListener)
* [`dispatchEvent`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#dispatchEvent)
* [`drillDownCharMap`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#drillDownCharMap)

### `DataError` object

The following subclass of [`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error) might be implemented by data models to use when they need to throw an error:

* [`DataError`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#DataError)

This helps identify the error as coming from the data model and not from Hypergrid (which uses its own `HypergridError`) or the application.

Sample code for creating a `DataError` object constructor:
```js
// Create a new class
function DataError(message) {
    this.message = message;
}

// Let it be a subclass of `Error'
DataError.prototype = Object.create(Error.prototype);

// Set the display name
DataError.prototype.name = 'DataError';

// Add to data model
MyDataModel.prototype.DataError = DataError;
```

## Data Model Events

Hypergrid listens for the following events, which may be triggered from a data model using the [`dispatchEvent`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#dispatchEvent) method injected into data models by Hypergrid.

On receipt, Hypergrid performs some internal actions before triggering grid event (actually on the grid's canvas element) with a similar event string (but with the addition of a `fin-` prefix). So for example, on receipt of the `data-changed` event from the data model, Hypergrid triggers `fin-data-changed` on the grid, which applications can listen for using [`grid.addEventListener('fin-data-changed', handlerFunction)`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/Hypergrid.html#addEventListener).

* [fin-hypergrid-schema-changed](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#event:fin-hypergrid-schema-changed)
* [fin-hypergrid-data-changed](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#event:fin-hypergrid-data-changed)
* [fin-hypergrid-data-shape-changed](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#event:fin-hypergrid-data-shape-changed)
* [fin-hypergrid-data-prereindex](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#event:fin-hypergrid-data-prereindex)
* [fin-hypergrid-data-postreindex](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#event:fin-hypergrid-data-postreindex)

## Example

The following is a custom data model with its own data and a minimum implementation.
```javascript
var data = [
     { symbol: 'APPL', name: 'Apple Inc.',                           prevclose:  93.13 },
     { symbol: 'MSFT', name: 'Microsoft Corporation',                prevclose:  51.91 },
     { symbol: 'TSLA', name: 'Tesla Motors Inc.',                    prevclose: 196.40 },
     { symbol: 'IBM',  name: 'International Business Machines Corp', prevclose: 155.35 }
 ];

 var schema = ['symbol', 'name', 'prevclose']; // or: `Object.keys(data)` although order not guaranteed

 dataModel = {
    getSchema: function() {
        if (!this.schema) {
            this.schema = schema;
            this.dispatchEvent('data-schema-changed');
        }
        return this.schema;
    },
    getValue: function(x, y) {
        return data[y][this.schema[x].name];
    },
    getRowCount: function() {
       return data.length;
    }
};
```
This simple example is a hard-coded plain object namespace.

## Data model base class

Although not a requirement, in practice data models are more typically class instances, making them a little bit more complicated than the above, but as they are not hard-coded, they're a lot more flexible.

Furthermore, data model classes typically are subclasses of [`DatasaurBase`](https://github.com/fin-hypergrid/datasaur-base) (also _not a requirement_).

Subclassing `DatasaurBase` provides the following:
* Supports _flat_ or _concatenated_ (aka _stacked_) data model structures
* Implements utility methods (see below)
* Implements [`DataError`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html#DataError).

(For more on subclassing, see the [next section](#subclasses-in-javascript).)

If your data model does not subclass `DatasaurBase` and…
* …does not implement `install`:
   * Hypergrid injects a rudimentary `install` method
* …does not implement `addListener`:
   * Hypergrid injects the default methods `addListener`, `removeListener`, `removeAllListeners` for external use and `dispatchEvent` for internal use.

Hypergrid then proceeds normally, calling `install` to install the unimplemented method fallbacks.

## Subclasses in JavaScript

JavaScript doesn't have real classes, which are creatures of compiled languages, involving compile-time declarations with compile-time semantics.

The phrase "subclass of" actually means "extending from" and refers to JavaScript prototypal inheritance, which all happens at run-time. To extend your data model from `DatasaurBase` simply means that that `DatasaurBase.prototype` is at the end of the data model's prototype chain (where "end" actually means second from the actual end, which is `Object`). For simple data models, it usually becomes the data model's prototype's prototype. In more complex data models, there may be additional prototypes in between, but `DatasaurBase` will still be at the "end."

There are many ways to "extend" a "class" in JavaScript. For instance, to make the plain object in the example above a subclass of `DatasaurBase`:
```js
Object.setPrototypeOf(dataModel, DatasaurBase.prototype);
```

Or, for a hypothetical `DataModel` constructor:
```js
Obect.setPrototypeOf(DataModel.prototype, DatasaurBase.prototype);
```

But the usual practice when working with Hypergrid data models is to use `DatasaurBase.extend` (functionally similar to [`Backbone.Model.extend`](http://backbonejs.org/#Model-extend).

For example, `DatasaurLocal`, the default data model that comes with Hypergrid, [does this](https://github.com/fin-hypergrid/datasaur-local/blob/master/index.js#L24).

Notes regarding `extend`:
1. Constructors extended in this way also get the `extend` shared method so they themselves can be subclassed.
2. All constructor code goes in a special method called `initialize`.
3. When a subclass is instantiated, all `initialize` functions are called in sequence, starting with the most senior prorotype's first.