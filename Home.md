# Hypergrid

Hypergrid is a [canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) grid rendering engine built with focus on performance.

## Creating Your Grid

Builds of the latest version of Hypergrid are available on the Github CDN [here](https://fin-hypergrid.github.io/) or on [NPM](https://www.npmjs.com/package/fin-hypergrid) as a node module for bundling.

### NPM Package

```bash
npm install fin-hypergrid
```

```javascript
const Hypergrid = require('fin-hypergrid');

const myGrid = new Hypergrid(container, options);
```

### Script Tag

```javascript
// The script tag exposes the Hypergrid constructor as fin.Hypergrid
const myGrid = new fin.Hypergrid(container, options);
```

### Parameters
#### container (optional)
Takes a dom element ID  as a string (i.e. `#myGrid`) to mount Hypergrid in. If no parameter is sent in, Hypergrid will mount in  a div with id `hypergrid`.
#### options (optional)
An object. These are the options used to instantiate the grid, i.e. `data`. 

### Data
The `data` you pass in to the options or via the `.setData()` method is an array of congruent objects.

```javascript
const data = [
    { name: 'Company 1', price: 300 },
    { name: 'Company 2', price: 200 },
    { name: 'Company 3', price: 150 },
    { name: 'Company 4', price: 500 },
    { name: 'Company 5', price: 999 }
];
```

Column properties can then be defined in the grid's behavior.

### What Happens

The grid is then rendered with as defined in the default settings [here](https://github.com/fin-hypergrid/core/blob/master/src/defaults.js), unless overridden in the instantiation.
