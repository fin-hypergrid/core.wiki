
> TO DO: Pending approval of this proposal, relevant portions of [Issue#614](https://github.com/fin-hypergrid/core/issues/614) to be merged into this wiki for more texture, in particular the discussion of the standard interface including its various classes of methods (required, optional, _etc._).

## Data source `interface` object

The data source constructor now accepts an optional object as a new (3<sup>rd</sup>) parameter.

The interface object is a plain object whose members' keys name the methods that may be called. The interface tells the data source what methods it is expected to handle. In addition, each method listed can specify a fallback function which handles _required_ and _optional_ methods differently.

### Standard interface definition
The actual standard interface is fully defined inside Hypergrid 3.0, including required, optional, and discretionary methods. (In particular, the four required methods are pretty much frozen.)

That said, for the reader's edification, here's what interfaces look like.

### Examples
Hypergrid defines a full interface template internally. Here are some examples of partial interfaces to be mixed in with the template:
```js
var interfaceAdditions = {
    getValue: function () { throw 'getValue not implemented'; }, // a required method (throws)
    getRow: getRowFallback, // an optional method (with an actual fallback)
    setValue: function() { console.warn('setValue not supported'); }, // a discretionary method (warns)
    hasRow: function(y) { } // a custom method (fails silently)
}
```
Developers usually only need to concern themselves with adding custom functions. This is made very easy by the shortcuts.

#### Warning and silent shortcuts
The following shortcuts, `undefined` and `null`, generate generic fallback functions for warnings and silent failure, respectively:
```js
var interfaceAdditions = {
    click: undefined, // generates a fallback function that issues a one-time console warning
    hasRow: null, // no fallback; fails silently
}    
```
> Note: `hasRow` is shown above failing silently for illustrative purposes only; generally, custom methods should always issue warnings.

#### Warning-only shortcut
An even simpler shortcut is supported to generate a warning fallback function (which is what you want for a custom method):
```js
var interfaceAdditions = 'click';
```
Or, when there multiple methods to add:
```js
var interfaceAdditions = [
    'click',
    'revealRow'
]
```

#### Extending the standard interface
Once you've defined your interface additions, here's how you actually extend the interface.

##### On grid instantiation
Include the additions in the options object with key `interface`:
``` js
var grid = new Hypergrid({ data: [...], ..., interface: interfaceAdditions });
```
##### After instantiation
You can always make explicit calls to extend the interface:
```js
grid.behavior.dataModel.dataSource.add(interfaceAdditions);
```
Just be aware that this needs to happen before the method in question is called!

### Actual fallback implementations
In the example above `getRowFallback` represents an actual fallback implementation, which is used as follows:
* Fallback functions are called only when the data source fails to handle the call.
* Fallback functions are passed all the call's parameters.
* Fallback methods are bound to the `dataModel` (_i.e.,_ the execution context).
* The fallback function's return value is passed back to the caller.

## How does all this work in a pipelined data source?
As noted, the data source's internal implementation is hidden from Hypergrid, but for the curious, in terms of a data source that has an internal transformation pipeline: The base class (datasaur-base) iterates through the interface object; for each member it sets up a bubbling loop for a method of that name. If at runtime a call bubbles up through the entire data source chain without finding an implementation for that method, it calls the fallback method (if there is one) or fails silently.

## Data source utility methods
Both of the following methods are implemented in `datasaur-base`'s prototype.

### `add(interfaceAdditions)`
Adds the interface to the data source. As illustrated above, `interfaceAdditions` can be a string, an array of string, or a hash of fallback functions or shortcuts with method names as the keys.

Not part of the interface proper because it is what defines the interface. Must be implemented on all data sources that don't extend from `datasaur-base`.

### `getOwnerOf(methodName)`
An optional convenience method that returns the object where the given method is defined; or `undefined` if not found. This allows overriding or deleting the found method at run-time.

This can be useful for testing purposes. Otherwise we do not recommend doing either. That said, a conceivable use case for an application would be to intentionally delete an implementation to force calls to use the fallback implementation.

## No default interface

Although I toyed with the idea of providing a default interface (in `datasaur-base`), I eventually decided against doing so. The application instantiating the data source (_i.e.,_ Hypergrid) is now required to pass the expected interface. (Any other applications that want to use the new data source design will just have to do so as well.)

### A word about the built-in `getRow` fallback

For performance, the `getRow` fallback does not attempt to build a row object with column name key/value pairs on every call. Rather, an "row accessor," an object of getters with column names as keys, is built or rebuilt only when the schema changes. A hidden (_i.e.,_ non-enumerable) property `$$rowIndex` is set by a hidden method `$$getRow` which returns the accessor itself. The getters are then executed only as they are accessed (of course).

So fairly performant since typically only a small handful of columns is access in this way. (I'm still investigating Hypergrid's use cases for `getRow`, eliminating them when possible, and making sure they are in fact not looping through all the columns!)

This row accessor object has an important defect: All references to row objects gotten in this way are actually to the same object, all reflecting the current value of `$$rowIndex`. Developers should avoid using `getRow` altogether. If the data source implements `getRow` the fallback is not in play. But if they do use the fallback, they need to keep this defect in mind. The work-around is to clone the object with `Object.assign({}, dataSource.getRow(y))` which will execute all the getters and assemble a new object with primitive values. Of course it is precisely this looping we want to avoid!

Note that the `getData` fallback copies each row object in this way.

If you really need to use `getRow()` and `getData()`, try to avoid the fallbacks by using a data source that implements them, especially `getData()`. Local data sources should always implement both since the implementations are truly trivial and performant. For example, `datasaur-local`'s implementations are simply `return this.data[y]` and `return this.data`, respectively.