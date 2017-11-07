## Modify A Specific Value
Hypergrid 2.0.2
```javascript
var dataModel = myGrid.behavior.dataModel;
dataModel.setValue(x, y, value)
```
### Parameters
#### x
The X coordinate of the target cell
#### y
The Y coordinate of the target cell
#### value
The value to update

_The upper left data cell represents the origin._

## Add Records
```javascript
var dataModel = myGrid.behavior.dataModel;
dataModel.dataSource.data.push(newRow);

//Draw update

myGrid.behaviorChanged();
```
newRow is an object of the same shape as the other data rows.