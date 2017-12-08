Hypergrid's grid renderer loops through the visible cells and calls each one's cell renderer to paint the cell.

This article covers:
* [Stopping/starting grid rendering](#stopping-starting-grid-rendering)
* [Scheduling grid rendering](#scheduling-grid-rendering)
* [Built-in grid renderers](#built-in-grid-renderers)
* [Rendering transparent or translucent cells and grids](#rendering-transparent-or-translucent-cells-and-grids)
* [Setting the grid renderer](#setting-the-grid-renderer)
* [Writing a grid renderer](#writing-a-grid-renderer)

## Stopping/starting grid rendering

_\[Section to be written.]_

## Scheduling grid rendering

_\[Section to be written.]_

## Built-in grid renderers

Hypergrid is currently packaged with five grid renderers:

[//]: # (The column header "Grid Renderer" contains and is surrounded by non-breaking spaces to widen the column to prevent renderer names from wrapping on their hyphens. Non-breaking hyphens would be inaccurate for cut & paste.)

      Grid Renderer       | Description
---|---
`by-columns` | Renders all cells over _consolidated_ column backgrounds, if any.
`by-rows` | Renders all cells over _consolidated_ row backgrounds, if any. Unsuitable as a clipping alternative.
`by-columns-and-rows`<br>_(default)_ | Renders all cells over _consolidated_ row backgrounds, if any; otherwise over consolidated column backgrounds, if any.
`by-columns-discrete` | Renders each column _discretely_ with its own background rect, and then its cells.
`by-cells` | This is the partial renderer, only rendering the cells that have changed since the last render. This only works for a static grid; when grid shape changes (including scrolling), it resets and defers to `by-columns-and-rows` for a full grid render.

Choosing a renderer is all about performance. The various renderers reflect different strategies for efficiently rendering the grid using the [`<canvas>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas) element's [https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D](CanvasRenderingContext2D), in particular the way cell backgrounds are painted.

Painting each individual cell's background proved too expensive. And unnecessary, considering that large regions of cells are "solid" — share the same background color, such as whole columns or rows. The view might have hundreds of cells but only a handful of solid regions. Painting the background of these regions in a single operation greatly improved the renderer speed because although the total number of _pixels_ that needed to be painted was the same, reducing the number of _fill operations_ had a significant impact. In other words, while the actual [blitter](https://en.wikipedia.org/wiki/Blitter) operation was super fast, repeatedly _setting up_ the blitter for each cell's [`fillRect`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fillRect) was taking a lot of time.

The first four renderer choices above (excepting `by-cells`, which is a special case) are adapted to different region shapes. As noted, all four are much faster than painting each cell's background individually. The difference between them is the strategies they use to discover rectangular regions of cell with the same background color. One approach is to fill a whole column of cells with the column background color (`by-columns-discrete`). An even faster approach is to "consolidate" adjacent regions, _i.e.,_ to find and fill each whole group of contiguous columns (`by-columns`) or rows (`by-rows`) of like background color in a single operation. Finally, the `by-columns-and-rows` renderer .

The `by-cells` renderer is a "difference engine." If all the cells have changed, this is the least performant renderer; but when only some of the cells have changed, it is the most performant (> 4x faster). This renderer turns out to be the best overall choice.

## Rendering transparent or translucent cells and grids

The way transparency is handled depends entirely on the [cell renderer](https://github.com/fin-hypergrid/core/wiki/cell-renderers).

The included `SimpleCell` cel renderer is sample code that demonstrates a number of features, among which is full support for transparency:
* When a cell's background color is set to `transparent` (or `#000000` or `#rgba(x,x,x,0)`) the grid background color will show through.
* When a cell's background color is set to translucent (`rgba(x,x,x,n)` where 0 < _n_ < 1), the `CanvasRenderingContext2D` blends the cell background color with the grid background color.
* If the grid's background color is also transparent or translucent, any page content (other HTML elements) positioned behind the grid will also show through.
* If the page background is also transparent or translucent, the desktop will also show through. (Note that although browsers do not generally offer this capability, other HTML containers might.)
* When a cell's foreground color is translucent, text is also blended against the cell's background, _etc._

Regarding transparency and rendering efficiency:
* When a cell is transparent, it's background is not painted at all, which saves time. 
* When a cell is translucent, the color blending that takes place actually takes _more_ time.

## Setting the grid renderer

Grid instances can specify different grid renderers.

### Changing the default renderer
The default renderer is set in `Hypergrid.defaults` (./src/defaults.js):
```js
    gridRenderer: 'by-columns-and-rows',
```
(This default pre-dated the `by-cells` renderer.)

### Resetting the default grid renderer
To change the default renderer for all new grid instances:
```js
Hypergrid.defaults.gridRenderer = 'by-cells';
```

### Resetting a grid's renderer
To change a particular grid instance's renderer (at any time):
```js
grid.renderer.setGridRenderer('by-cells');
```

## Writing a grid renderer

_\[Section to be written.]_