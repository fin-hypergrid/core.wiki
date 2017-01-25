## Hypergrid cells can contain images

Hypergrid cell renderers can flexibly display images by calling the 2D graphics context's `drawImage()` method to render image data into the cell.

## `SimpleCell` renders images

The included `SimpleCell` cell renderer, for example, can render left-side, center, and right-side icons within data row cells. Images are provided to `SimpleCell` as registered image names. _(See **Image registry** below for more about the image registry.)_

## Specifying an image to render

Image names are specified to `SimpleCell` either declaratively in a cell property or programmatically in the cell value:

```javascript
// declaratively, for a specific column
grid.behavior.getColumn(3).properties.rightIcon = 'triangle';

// declaratively, for the cell in the 6th data row
grid.behavior.setCellProperty(3, 5, 'rightIcon', 'triangle');

// programmatically in the value of the cell in the 8th data row
var value = [null, 23, 'rightIcon'];
grid.setValue(3, 7, value);
```

The array in the last example above is respected by `SimpleCell` as an alternative to a scallar value to display. The three elements represent the three icon positions (left, center, right). You can set each to a different image. In addition, the 2nd element can contain actual data to be (formatted and) displayed. So in the example above, the value `23` is displayed in the cell, along with a right-side icon.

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

The registry comes pre-loaded with a few icon images. You can see these in the registry hash:

```javascript
console.log(Object.keys(imageRegistry));
```

For example, the checkbox found in the row number column has two images, one for when the checkbox is empty (`unchecked`); and one for when it is checked (`checked`).

### Replacing the built-in images

If you wish to replace any of these images with your own, simply reset their `src` property. Suppose for example that you had replacement images for `checked` and `unchecked`:

```javascript
imageRegistry.checked = myCheckedImage;
imageRegistry.unchecked = myUncheckedImage;
```

(See below for how to get images into variables.)

### Turning off a built-in image

If you wish to prevent a built-in image from rendering at all, set it to a blank image (typically a 1-pixel x 1-pixel image containing a single transparent pixel). For example, to do away with the checkbox icons altogether:

```javascript
var transparentPixel = new Image();
transparentPixel.src = 'data:image/gif;base64,R0lGODlhAQABAAAAACH5BAEKAAEALAAAAAABAAEAAAICTAEAOw==';
imageRegistry.checked = imageRegistry.unchecked = transparentPixel;
```

### Image size

It is up to the cell renderer programmer to make sure the image is rendered neatly within the cell. The easiest way to do this is to not worry about it all, which works fine so long as you keep the images small (which is why we're referring to them as "icons"). In particular, keep the height ≤ the row height. As a general rule, you want to avoid defining a clipping region because of the cost: Clipping every cell will significantly slow down grid rendering. That said, you _could_ clip just those cells with images in danger of overflowing the cell boundaries. But of course you don't really want your image to be clipped anyway, right? So that is probably the wrong approach. On the other hand, having the image overflow the cell boundaries is even worse. Best advice is, again, to keep the images small.