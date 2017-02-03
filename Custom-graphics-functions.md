To customize the 2d graphics context operations at a low level, you can add your own methods to it.

This approach has several advantages:

* Such methods are naturally visible to cell renderers through their 1st parameter (`gc`).
* Calling such methods is more performant than calling a local function and passing the graphics context in with `Function.prototype.call`.
* Graphics code reads cleanly.

Consider the included `SimpleCell` renderer. Instead of calling `gc.fillText` it calls a custom method `gc.simpleText`.

`gc.simpleText` is simply set to `gc.fillText` on grid instantiation. If you don't override it, you get the default `fillText` functionality. To override it with a custom implementation:

```javascript
grid.canvas.gc.simpleText = grid.canvas.bc.simpleText = myCustomFillTextMethod;
```

The default graphics context aliases (method synonyms) are defined in src/lib/Canvas.js:

```javascript
Canvas.graphicsContextAliases = {
    simpleText: 'fillText'
};
```

For example, to register `altFont` as an alias for `gc.font`, do the following before instantiating any grid objects:

```javascript
var Canvas = require('fin-hypergrid/src/lib/Canvas.js');
Canvas.graphicsContextAliases.altFont = 'font';
```

What happens is that on instantiation, each grid gets a `Canvas` object with a `gc` (graphics context) object (and a similar `bc` object) with all aliases pre-assigned as synonyms for their named methods. After instantiation, `grid.canvas.gc.simpleText` holds a reference to `grid.canvas.gc.fillText`. Calls to the former are _exactly equivalent_ to calls to the latter in terms of performance (and in every other way).







We have tested this capability in Chrome, FireFox, Safari, and Internet Explorer.