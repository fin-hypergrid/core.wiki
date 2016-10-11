### Definition

Plug-ins (or "add-ons") are basically mix-ins; there is no real plug-in "architecture" at this time other than the installation methodology described here.

### Where found

Plug-ins currently live in the `add-ons` folder and are not part of Hypergrid "core," _i.e.,_ not part of the [browserfied build](http://openfin.github.io/fin-hypergrid/build/hypergrid.js) on the CDN.

### Single `.js` file _vs._ npm module

Plug-ins, like Hypergrid itself, are reduced by a build process (using [Browserify](http://browserify.org/)) to a single `.js` file and output to the [build folder](http://openfin.github.io/fin-hypergrid/build) as both [dev](http://openfin.github.io/fin-hypergrid/build/hypergrid.js) and [min](http://openfin.github.io/fin-hypergrid/build/hypergrid.min.js) (minified; no source map) versions. From there they can be referenced in a `<script>` tag's `src` attribute.

However, also like Hypergrid, they are also [npm modules](https://docs.npmjs.com/getting-started/what-is-npm) which you, as the application developer, can "require" into your own browserified build. (None of them have been published yet, however, and we have not decided which ones we will publish and which we will simply leave as sample code. Until such time as they are published, you can use them as local npm modules.)

The npm module approach has several advantages, starting with the fact that your code will be reduced to a single file, requiring a single `<script>` tag (as opposed to separate `<script>` tags for all your files and plug-ins). (By long-standing convention, web pages read script files sequentially by default. This can obviously impact the page's load time. Even when marked as asynchronous, browsers typically can only read up to four files at a time.)

### Types of plug-ins

There are two basic types of plug-ins, consisting of:

* A _simple API_ - a plain object with a `preinstall` and/or an `install` method
* An _object API_ - an object constructor

#### Simple API plug-ins

Each simple API plug-in is installed by calling its `preinstall` and `install` methods as follows:

1. _Before_ grid initialization (before the grid's daughter objects have been instantiated)
   * Calls `preinstall` method
   * First arg: `Hypergrid.prototype` (see examples)
   * Additional args: Custom args per plug-in requirements
2. _After_ grid initialization (after all the grid's daughter objects have been instantiated)
   * Calls `install` method
   * First arg: `myGrid` (a grid instance; see examples)
   * Additional args: Same args as in first call

#### Object API plug-ins

Object API plug-ins are always installed by instantiating them as follows:
* Called with `new` keyword
* Instantiated _after_ grid initialization (after all the grid's daughter objects have been instantiated)
* First arg: `myGrid` (a grid instance; see examples)
* Additional args: Custom args per plug-in requirements

### Implicit installation

Simply pass a `plugins` option to the Hypergrid constructor with a list of plug-ins:

```javascript
var plugins = [...]; // list of plug-ins to install
var myGrid = new Hypergrid({ plugins: plugins });
```

That's it; you're done! Hypergrid calls its `installPlugins` method which does all the heavy lifting. This method is called twice, once both before grid initialization and again after grid initialization.

### Explicit installation

For finer control, you could call `installPlugins` yourself before and/or after Hypergrid instantiation. The following accomplishes exactly the same thing as the implicit installation described above.

```javascript
var plugins = [...]; // list of plug-ins to install
Hypergrid.prototype.installPlugins(plugins);
var myGrid = new Hypergrid(...);
myGrid.installPlugins(plugins);
```

### Additional install arguments

Sometimes a plug-in installation will require install options. `installPlugins` passes any additional arguments included in the `pluginSpec`. The typical design pattern is a single additional argument called `options`, a hash of options. See below for an example.

### API names
The simple API or the new object resulting from the object API instantiation is saved when and only when the API has a name. APIs are named as follows (in priority order):
1. As named in the `pluginSpec`
2. The _simple API_ object has a `name` property
3. The instantiated _object API_ object has a `name` or `$$CLASS_NAME` property
4. Unnamed if none of the above

### Saving API references
If named, a reference to each shared plugin is saved in `Hypergrid.plugins` and a reference to each instance plug-in is saved in `this.plugins`. If the plug-in is unnamed, no reference is kept.

### Plug-in specs

The `pluginSpec` mentioned above is actually just a jsdoc typedef name. It takes any of the following forms:
* `undefined` (or any other falsy value) - This is a no-op (fails silently).
* A reference to a plug-in API - Installs the plug-in as explained above.
* An array:
   * _Optional:_ Plug-in name (a string).
   * Reference to plug-in API.
   * _Optional:_ Additional installation parameter(s).

### Example

Putting it all together:

```javascript
var plugins = [
    undefined, // no-op
    [], // also a no-op
    require('hypergrid-totals'), // has `preinstall` method (a shared plug-in)
    [require('hypergrid-group-view'), { includeSorter: true} ]
];
```

The pluginSpec array defined above can either be passed to the Hypergrid constructor as an option or can be used in an explicit `installPlugins` call:

```javascript
var myGrid = new Hypergrid({ plugins: plugins });
```

or

```javascript
Hypergrid.prototype.installPlugins(plugins); // calls plug-in APIs' `preinstall` methods
var myGrid = new Hypergrid(...);
myGrid.installPlugins(plugins); // calls simple APIs' `install` methods; instantiates object APIs
```

One final note: If you have only one plugin, you may supply the single `pluginSpec` without having to make it an array.