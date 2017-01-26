## Hypergrid cells can contain images

Hypergrid cell renderers can flexibly display images by calling the 2D graphics context's `drawImage()` method to render image data into the cell.

## The default cell renderer

The default cell renderer is the included `SimpleCell` cell renderer, for example, can render left-side, center, and right-side icons within data cells.

(Much of the following describes this cell renderer's options and capabilities. If these capabilities do not suit your needs, you do have the additional option of writing your own cell renderer.)

## Specifying an image

Images can be specified to `SimpleCell` in one of two ways:

0. _Declaratively_ as image names
0. _Programmatically_ as fully realized `Image` objects

### Specifying an image declaratively

Images are specified declaratively as property values.

#### Icon properties

Hypergrid has a cascading structure of properties objects, beginning with the grid properties object; then specific columns extended from that object; and (optionally) specific cells extended from the column properties objects. Thus for example, if a column does not declare a specific property of its own, the value defaults to that of the grid property of the same name. (See the *_Properties_* wiki for more information.)

Specify an image in one or more of the following properties:

* `leftIcon`
* `centerIcon`
* `rightIcon`

#### Icon property values

The values must be registered image names. (See _Image registry_ below.) For example, to set the right-side icon to an image registered as "triangle":

```javascript
// declare an image for all cells in a specific column
grid.behavior.getColumn(3).properties.rightIcon = 'triangle';

// declare an image for a specific cell in a specific column
grid.behavior.getColumn(3).setCellProperty(5, 'rightIcon', 'triangle');
// or:
grid.behavior.setCellProperty(3, 5, 'rightIcon', 'triangle');
```

#### Calculated property values

Instead of declaring a primitive string value for a property, it is also possible to [define a getter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects#Defining_getters_and_setters) for the property.

Let's suppose for example that you want to show a green, yellow, or red dot (using the "traffic light" metaphor) in all the cells in a specific column, as a function of each cell's value. Let us further suppose that this column contains a percentage and we want all values < 20% to appear red; all values > 80% to appear green; and all values in between to appear yellow.

```javascript
var iconGetterDescriptor = {
    get: function() {
        return this.value < .2 ? 'red'
            : this.value > .8 ? 'green'
            : 'yellow';
    }
};

Object.defineProperty(grid.behavior.getColumn(3).properties, 'rightIcon', iconGetterDescriptor);
```

The execution context (the `this` value) for property getters is the relevant properties object itself, which will include at render time additional properties added by the renderer, such as `value` in the above.

Note that a property defined as a getter in this way is read-only and cannot be set to an explicit value. This is generally appropriate for a calculated value. To subsequent set such a property (_i.e.,_ to override the getter), you must first delete the getter. This can be made transparent by adding the following setter to the property descriptor above:

```javascript
iconGetterDescriptor.configurable = true;
iconGetterDescriptor.set = function(value) {
    delete this.rightIcon; // undef the getter/setter (ie, delete self)
    this.rightIcon = value; // define and set a simple prop
};
```

### Specifying an image programmatically

Images are specified declaratively as cell value arrays.

```javascript
// set the value of the a specific cell in a specific column
var value = [null, 23, images.triangle];
grid.setValue(3, 7, value);
```

The array above is respected by `SimpleCell` as an alternative to a scalar value to display. The three elements represent the three icon positions (left, center, right). You can set each to a different image object. Alternatively, the 2nd element can contain actual data to be formatted and displayed. So in the example above, the value `23` is displayed in the cell, along with a right-side icon.

This handling of three-element arrays is specifically a feature of the `SimpleCell` cell renderer and not a general feature of Hypergrid.

These values are fully realized `Image` objects (not registered image names as with the declarative property values discussed in the preceding section), and as such they cannot be defined as getters. Nor does the current implementation of `SimpleCell` allow them to be defined as functions to be executed. `SimpleCell` assumes that if defined, the 1st and 3rd (left image and right image) values are `Image` objects and will try to display them as such; and if the 2nd value is defined as an `Image` object it will be displayed centered as such; otherwis it will be formatted and displayed as a data value (aligned as per the value of the `halign` property).

## Image registry

The image registry is a simple hash of image names paired with `Image` objects.

To register an image:

### Method A: Images loaded on the page

This approach gets the data directly from an image file loaded with the page response.

#### Step 1: Request the image data be loaded with the page:

```html
<body>
    ...
    <img id="triangle-icon" style="display:none" src="my-triangle-icon.png">
    ...
</body>
```

#### Step 2: Locate the image registry:

```javascript
// if using the fin-hypergrid.js build
var imageRegistry = fin.Hypergrid.images;

// if using the fin-hypergrid npm module
var imageRegistry = require('fin-hypergrid/images');
```

The image registry is merely a JavaScript hash of `window.Image` objects.

#### Step 3: Register the image for SimpleCell use

Make sure the image is loaded. (For example, by waiting for the image's or the window's [load](https://developer.mozilla.org/en-US/docs/Web/Events/load) event.) Then register the image:

```javascript
// register the image under the name "tricon"
imageRegistry.tricon = document.getElementById('triangle-icon');
```

### Method B: Raw image data

To avoid depending on external files, you can encode the binary image data in [Base64 text format](https://en.wikipedia.org/wiki/Base64). There are many utilities available to help you do this, such as [this web client one](http://base64encode.net/base64-image-encoder); and my [`gulp-imagine-64`](https://www.npmjs.com/package/gulp-imagine-64) npm gulp module.

Once you have the data, to register the image under the name "tricon" for example:

```javascript
var img = new Image();
img.src = 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAkAAAAECAYAAABcDxXOAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAAadEVYdFNvZnR3YXJlAFBhaW50Lk5FVCB2My41LjExR/NCNwAAABpJREFUGFdjgIL/eDAKIKgABggqgAE0BQwMAPTlD/Fpi0JfAAAAAElFTkSuQmCC';
imageRegistry.tricon = img;
```

## Built-in images

The registry comes pre-loaded with a few icon images (using the raw image data method described above). You can see these in the registry hash:

```javascript
console.log(Object.keys(imageRegistry));
```

For example, the checkbox found in the row number column uses two of these images, one for when the checkbox is empty (`unchecked`); and one for when it is checked (`checked`).

### Replacing the built-in images

If you wish to replace any of these images with your own, simply override them with a different `Image` object or reset their `src` property. Suppose for example that you had replacement images for `checked` and `unchecked`:

```javascript
imageRegistry.checked = myCheckedImage;
imageRegistry.unchecked = myUncheckedImage;
```

(See _Image Registry_ above for how to get images into variables.)

### Overriding the row handle images

The row handle column has its own properties object. This object has a getter defined for `leftIcon` as described above in _Calculated property values._ This getter chooses between the `'checked'` _vs._ `'unchecked'` registered image names based on whether or not the row in question is currently unselected _vs._ selected, respectively.

#### Putting the row handle images on the right

If you prefer to put the checkboxes on the right, you could "move" the getter to the `rightIcon` property:

```javascript
var iconGetterDescriptor = Object.getOwnPropertyDescriptor(rowHeaderProps, 'leftIcon');
delete rowHeaderProps.leftIcon;
Object.defineProperty(rowHeaderProps, 'rightIcon', iconGetterDescriptor);
```

Although you could similarly move it to the `centerIcon` property, the cell value (the row number) would override it so it would be pointless.

#### Blanking the row handle images

One way to eliminate the row handle column's checkboxes entirely might be to delete this getter and replace it with an unregistered image name:

```javascript
var rowHeaderProps = grid.behavior.columns[-1].properties.rowHeader;
delete rowHeaderProps.leftIcon;
rowHeaderProps.leftIcon = '';
```

The default property `grid.properties.leftIcon` normally remains undefined but could be set to something, which is why it is safer to redefine `leftIcon` as we have done above.

Another way would be to delete the images from the registry (although that would render them unusable for any other purpose):

```javascript
delete imageRegistry.checked;
delete imageRegistry.unchecked;
```

### Image size

It is up to the cell renderer programmer to make sure the image is rendered neatly within the cell. The easiest way to do this is to not worry about it all, which works fine so long as you keep the images small (which is why we're referring to them as "icons"). In particular, keep the height ≤ the row height. As a general rule, you want to avoid defining a clipping region because of the cost: Clipping every cell will significantly slow down grid rendering. That said, you _could_ clip just those cells with images in danger of overflowing the cell boundaries. But of course you don't really want your image to be clipped anyway, right? So that is probably the wrong approach. On the other hand, having the image overflow the cell boundaries is even worse. Best advice is, again, to keep the images small.