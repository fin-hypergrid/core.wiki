## `getRow` usage

The [default `getRow` implementation]() is injected when the data model has no implementation of its own (along with all the methods marked "injected" in [the API doc](file:///Users/joneit/repos/fin-hypergrid/doc/dataModelAPI.html).

For performance, the `getRow` fallback does not attempt to build a row object with column name key/value pairs on every call. Rather, an "row accessor," an object of getters with column names as keys, is built or rebuilt only when the schema changes. A hidden (_i.e.,_ non-enumerable) property `$$rowIndex` is set by a hidden method `$$getRow` which returns the accessor itself. The getters are then executed only as they are accessed (of course).

So fairly performant since typically only a small handful of columns is access in this way. (I'm still investigating Hypergrid's use cases for `getRow`, eliminating them when possible, and making sure they are in fact not looping through all the columns!)

This row accessor object has an important defect: All references to row objects gotten in this way are actually to the same object, all reflecting the current value of `$$rowIndex`. Developers should avoid using `getRow` altogether. If the data source implements `getRow` the fallback is not in play. But if they do use the fallback, they need to keep this defect in mind. The work-around is to clone the object with `Object.assign({}, dataSource.getRow(y))` which will execute all the getters and assemble a new object with primitive values. Of course it is precisely this looping we want to avoid!

Note that the `getData` fallback copies each row object in this way.

If you really need to use `getRow()` and `getData()`, try to avoid the fallbacks by using a data source that implements them, especially `getData()`. Local data sources should always implement both since the implementations are truly trivial and performant. For example, `datasaur-local`'s implementations are simply `return this.data[y]` and `return this.data`, respectively.

## Why you shouldn't (ab)use `getData`

`getData` is not called by Hypergrid and should not be called by applications either. That said, if called it will return results. However...

`getData` should _not_ be used as a general purpose way to inspect or search grid data. The reason for this advice is that applications should make no assumptions about how the underlying data model maintains its data. While data models that maintain an internal array of `dataRow` objects will be performant (returning a reference to that array), other data models may have no such internal structure. Therefore, _on each and every call_ to `getData()`, such data models will construct a `dataRow` object for each row of data, and construct an array to contain them. This obviously cannot be performant for any sizable grid as it requires copying the data.

Even when you know your data model is simply returning a reference to an internal data array, you are strongly advised against using `getData` for any purpose other than exporting data. Should your application need to be retrofitted down the road with a data model that is not performant in this respect, you will have a serious performance problem.

The typical anti-pattern use case for calling `getData` is to iterate through the rows to analyze or translate the data in some way. _Do not do this!_ Such data analysis should _never_ be performed at the application level but rather should be built into your data model.

Even using `getData` for its intended purpose may be problematical for large numbers of rows, subject to memory constraints.