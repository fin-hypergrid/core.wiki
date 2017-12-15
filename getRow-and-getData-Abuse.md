> TO DO: Needs editing and expansion, particularly regarding `getRow` which is absent from this page so far.

## Why you shouldn't (ab)use `getData`

`getData` is not called by Hypergrid and should not be called by applications either. That said, if called it will return results. However...

`getData` should _not_ be used as a general purpose way to inspect or search grid data. The reason for this advice is that applications should make no assumptions about how the underlying data model maintains its data. While data models that maintain an internal array of `dataRow` objects will be performant (returning a reference to that array), other data models may have no such internal structure. Therefore, _on each and every call_ to `getData()`, such data models will construct a `dataRow` object for each row of data, and construct an array to contain them. This obviously cannot be performant for any sizable grid as it requires copying the data.

Even when you know your data model is simply returning a reference to an internal data array, you are strongly advised against using `getData` for any purpose other than exporting data. Should your application need to be retrofitted down the road with a data model that is not performant in this respect, you will have a serious performance problem.

The typical anti-pattern use case for calling `getData` is to iterate through the rows to analyze or translate the data in some way. _Do not do this!_ Such data analysis should _never_ be performed at the application level but rather should be built into your data model.

Even using `getData` for its intended purpose may be problematical for large numbers of rows, subject to memory constraints.