**ADVISORY for those upgrading directly from Hypergrid v2.0:** Before reading the following **Hypergrid 3.0** release notes, it is essential to review [_Release Notes: v2.1.0_](https://github.com/fin-hypergrid/core/wiki/Release-Notes%3A-v2.1.0) from 13 Jan 2018, as well as the notes on the [_Releases_](https://github.com/fin-hypergrid/core/releases) page for the 2.1 patches:
* `2.1.2` (30 Jan 2018)
* `2.1.3` (15 Feb 2018)
* `2.1.4` (22 Feb 2018)
* `2.1.5` (6 Mar 2018)
* `2.1.6` (16 Mar 2018)
* `2.1.7` (13 Apr 2018)

## Contents

The main features of the 3.0.0 release are:

* [Data model](#data-model)
  * [Behaviors and data model adapters](#behaviors-and-data-model-adapters)
  * [Implementing a custom data model](#implementing-a-custom-data-model)
    * [Overriding the default data model](#overriding-the-default-data-model)
    * [Data model interface spec](#data-model-interface-spec)
  * [Data model events](#data-model-events)
* [Schema](#schema)
  * [Schema dictionary](#schema-dictionary)
* [Properties](#Properties)
  * [Property layering](#property-layering)
  * [Row & cell property storage](#row--cell-property-storage)
* [Modules](#modules)
  * [Module hooks](#module-hooks)
  * [Module loader](#module-loader)
* [New API members](#new-api-members)
  * [`version` property](#version-property)
  * [`addState` method](#addstate-method)
* [Themes](#themes)
   * [Theme Registry](#theme-registry)
   * [Grid `theme` setter](#grid-theme-setter)
   * [Removing themes](#removing-themes)
   * [Captured polymer themes](#captured-polymer-themes)
* [Miscellaney](#miscellaney)
* [Deprecated documents](#deprecated-documents)

## Data model

> **TL;DR**
> * `grid.behavior.dataModel` is no longer a built-in object; this property now references the external data model directly (previously referenced through `grid.behavior.dataModel.dataSource`, now deprecated).
> * The default data model can now be overridden at run-time with an instantiation option.
> * The external data model interface spec has been published as [_Data Model API_](https://github.com/fin-hypergrid/core/wiki/Data-Model-API). The interface has been stripped down to three essential methods: `getSchema`, `getRowCount`, and `getValue`.

The current code base assumes a data model API accessible through `grid.behavior.dataModel` that conforms to a certain minimum interface.

Hypergrid prior to v3 drove the data model: It instantiated the built-in data model, loaded it with data, updated its data, _etc._ In this approach, Hypergrid could make necessary rendering calls around the data model calls. 

The new approach is to present to Hypergrid a fully realized, independently managed data model, that can drive Hypergrid (rather than the other way around) by dispatching _data events_ (such as `fin-hypergrid-data-changed` or `fin-hypergrid-schema-changed`), which Hypergrid responds to by making the necessary internal calls.

### Behaviors and data model adapters

Each instantiated hypergrid object has an instance of a behavior object which in turn has an instance of a data model adapter object that wraps an external data model.

Beginning with version 1.3.0, Hypergrid offered a `Behavior` constructor option to override the default behavior. The idea was, because the behavior instantiated the data model adapter and hosted the reference to it, replacing the behavior would let developers replace the data model. At least in theory. As it turned out, overriding the behavior was of little use. Although the behavior owned the data model reference, it did not have an exclusive on data model access; references to `behavior.dataModel` appear throughout the code base, not just in the default behavior.

The data model adapter concept is a good one, letting Hypergrid work with any kind of data model. However, with no easy way to override the default data model adapter without forking Hypergrid, the concept was rarely taken advantage of. There was also no published data model interface specification, a non-starter for most developers.

### Implementing a custom data model

Version 3 addresses both the above problems as its primary design goals. It makes it easy to override the data model at [run-time](https://en.wikipedia.org/wiki/Run_time_(program_lifecycle_phase)). With version 3 we are publishing (for the first time) a formal data model interface spec.

#### Overriding the default data model

Version 3 introduces a `DataModel` constructor option as well as a `dataModel` (small "d") instance option, either of which developers can use to override the default data model at run-time. This second option, `options.dataModel` (small "d") is probably the more useful of the two. It can be defined and managed directly by the application even before (as well as after) being handed to `new Hypergrid(options)`. Developers will continue to use the `Local` behavior (or a descendant of `Local`) while supplying a custom data model through one of these new instantiation options.

But notice we have dropped the term _data model adapter_ here for _data model._ Version 3 eliminates the adapter layer entirely. Formerly, `grid.behavior.dataModel` was an internal object that referenced an external object, `grid.behavior.dataModel.dataSource` and made certain assumptions about the structure and behavior of that external object.

As of 3.0, there is no longer an internal data model object. Hypergrid's existing calls to methods of `grid.behavior.dataModel`, which previously called the data model adapter, now call the external data model directly.

While an adapter is a useful concept, having this extra layer of indirection as a permanent and necessary part of the Hypergrid design is unnecessary. Applications with alien data model interfaces will wrap them in their own custom adapters before handing them to Hypergrid (which is very likely how developers have been solving this problem up to now anyway).

This "external" data model will actually be either the included default data model or an alternative supplied by the application using one of the options above. In any case, Hypergrid no loner makes any assumptions about the data model's internal design or implementation details, now seeing it as a [_black box_](https://en.wikipedia.org/wiki/Black_box) object that conforms to the interface.

#### Data model interface spec

We have stripped the data model down to its bare minimum, making for a very light-weight interface.

The v3 external data model is an object that implements at least the three required methods `getRowCount()`, `getSchema()`, and `getValue(x, y)`.

For the v3 data model interface specification, please see:
* [_Data Model API_](https://github.com/fin-hypergrid/core/wiki/Data-Model-API) wiki page, which references the…
* [DataModel](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/DataModel.html) Interface jsdoc page.

### Data model events
Please see the [Events](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/dataModelAPI.html#event:fin-hypergrid-data-changed) section of the API doc for a list of data model events.

## Properties

### Property layering

Control of the order in which property layers are applied for cell rendering was added as the [`propClassLayers`](https://github.com/fin-hypergrid/core/wiki/Release-Notes%3A-v2.1.0#property-layers) property in `v2.1.0`.

As a convenience feature, `v3.0.0` merely adds a collection of layering configurations, `propClassLayersMap`. Use these predefined configurations to easily set the `propClassLayers` array:
```js
grid.properties.propClassLayers = grid.properties.propClassLayersMap.DEFAULT;
```
Like `propClassEnum`, it is defined in the properties object merely as a means of making it universally available wherever props are available.

It comes with two predefined configurations (developer are free to add their own custom configurations):

Configuration | Description
--- | ---
`DEFAULT` | (grid properties) ← column properties ← row stripe properties ← row properties ← cell properties
`NO_ROWS` | (grid properties) ← (column properties) ← cell properties

(Parentheses above indicate implicit properties collections that are part of the prototype chain of the non-parenthesized collection appearing to its right.)

Setting the `propClassLayers` array, besides affecting the appearance of the grid, can also significantly affect performance. Therefore, although row properties are on by default, if an application is not using them, better performance will be realized by eliminating them from the list with:
```js
grid.properties.propClassLayers = grid.properties.propClassLayersMap.NO_ROWS;
```

### Row & cell property storage
Row and cell properties are row-specific things that necessarily parallel the row data (as "row metadata" or simply "metadata"). The metadata can be stored in the data rows themselves or in a separate parallel data structure. Storing it with the data rows makes it especially convenient to persist the metadata along with the actual row data.

The default local data model stores metadata in a "hidden" column in the data rows.

As explained in the wiki page on this subject, [_Row and cell properties as metadata_](https://github.com/fin-hypergrid/core/wiki/Row-and-cell-properties-as-metadata), if not implemented by the data model itself, Hypergrid injects default implementations for [`getRowMetadata(y, create)`]() and [`setRowMetadata(y, newMetadata)`]() into the data model which store the metadata in a separate array or hash, `this.metadata`.

The wiki page [_Row and cell properties as metadata_](https://github.com/fin-hypergrid/core/wiki/Row-and-cell-properties-as-metadata) has been updated to include these new interface additions.

## Modules

Hypergrid keeps a list of module references in `Hypergrid.modules`, the source for both module hooks and modules loaded with `Hypergrid.require()`.

### Module hooks
Some members of `Hypergrid.modules` are "hooks," references to modules that can easily be overridden with alternatives (that implement the same interface, of course). When a piece of Hypergrid code needs access to one of these external modules, it references it through its hook in `Hypergrid.modules` rather than through `require()`. This way, if the hook is overridden, Hypergrid will use the override.

Hooks inlcude... \[to be filled in later].

### Module Loader

The Hypergrid Module Loader implementation (`Hypergrid.require()`) has been expanded somewhat.

See the [_Client Modules_](https://github.com/fin-hypergrid/core/wiki/Client-Modules) wiki for details.

To encourage the use of this built-in module loader, direct access to selected internal modules has been deprecated with a warning that it will be removed in v4.

> NOTES:
> 1. All of the `require`s below will work as is on the client side from within a Hypergrid Client Module or from within an unwrapped script by using `fin.Hypergrid.require` instead.
> 2. `Hypergrid.require` does not expect `require` strings to end in `/`, `.js`, `/index`, or `/index.js` so please omit.

#### Accessing internal modules

Deprecated usage<br>_(issues warning)_ | Favored usage
---|---
`fin.Hypergrid.lib.module` | `require('fin-hypergrid/src/lib/module')`
`fin.Hypergrid.features.module` | `require('fin-hypergrid/src/features/module')`
`fin.Hypergrid.behaviors.module` | `require('fin-hypergrid/src/behaviors/module')`
`fin.Hypergrid.dataModels.module` | `require('fin-hypergrid/src/dataModels/module')`
`fin.Hypergrid.images` | `require('fin-hypergrid/images')`
`fin.Hypergrid.Base` | `require('fin-hypergrid/src/Base')`

For completeness `require('fin-hypergrid/src/defaults')` also works although `Hypergrid.defaults` (synonym: `Hypergrid.properties`) remains the favored usage.

#### Accessing external modules

The following modules are all part of the build and can be accessed without loading them separately with `<script>` tags:

Deprecated usage | Favored usage
---|---
`window.datasaur.base`<br>_(throws error)_ | `require('datasaur-base')`
`fin.Hypergrid.lib.DataSourceOrigin`<br>_(throws error)_ | `require('datasaur-local')`
`fin.Hypergrid.lib.fields`<br>_(issues warning)_ | `require('fin-hypergrid-field-tools')`
`fin.Hypergrid.rectangular`<br>_(issues warning)_ | `require('rectangular')` | Deprecated usage issues warning.
_(Not previously accessible)_ | `require('extend-me')`
_(Not previously accessible)_ | `require('scrollbar')`<br>_(a.k.a `finbars`)_
_(Not previously accessible)_ | `require('mustache')`
_(Not previously accessible)_ | `require('object-iterators')`
_(Not previously accessible)_ | `require('overrider')`

> **Special note regarding the two "datasaur" modules.** _(This note pertains only to applications using the build file from the CDN.)_ Although the two "datasaur" modules are still in the build _and_ the local data source is still used by default, this usage is deprecated as of 3.0.0 and a console warning will be issued. In a future version, they will be removed from the build and there will be no default data source. The fact that it still included in the 3.0.0 build and still used by default is purely a courtesy to help wean developers off of depending upon it. Developers should start getting used to this now by "bringing their own" data source. We have made this easy by wrapping them as Hypergrid Client Modules on the CDN. What this means is that the `require` (or `Hypergrid.require` as the case may be) syntax will continue to work, but the modules will need to be loaded explicitly with `<script>` tags.


## New API members

### `version` property

A new property `version`, containing the Hypergrid module version number from package.json, is now available to all instances of classes extended from `Base`.

### `addState` method

Similar to `setState` except does not clear the state (_i.e.,_ grid properties) first.

Updated to use `Object.assign()` rather than a polyfill loop.

Also, moved `createColumns()` call from `setState` to `clearState` because columns carry state (_i.e.,_ column properties).


## Themes

Moved all code dealing with themes from Hypergrid.js to a new file themes.js.

### Theme Registry
\[Content needed.]

#### New method: `registerThemeCollection()`
Registers a whole hash of themes all at once. Just a one liner with a loop.

### Grid `theme` setter
\[Content needed.]

### Removing themes
\[Content needed.]

### Captured polymer themes
\[Content needed.]

#### New repo: [`fin-hypergrid-themes`](https://github.com/fin-hypergrid/themes)
Also created a new repo and moved the unused buildTheme.js file to it. This file contains the `buildTheme` function which is verbatim from the original polymer version of Hypergrid (except renamed from `buildPolymerTheme`). It builds a Hypergrid theme object from a loaded Polymer Theme CSS stylesheet. It is still useful since you can utilize a Polymer Theme without having to be a Polymerized app.

Also included in the repo are:
* The `theme` folder from the Polymer version containing the 16 Polymer Theme CSS stylesheet files.
* A folder of 16 Hypergrid theme objects pre-built from the stylesheets.

To build a new theme object from a loaded and enabled Polymer Theme CSS stylesheet:
```js
var Hypergrid = require('fin-hypergrid');
var buildTheme = require('fin-hypergrid-themes').buildTheme;
Hypergrid.registerTheme(buildTheme());
```
To register all the pre-built theme objects:
```js
Hypergrid.registerThemeCollection(require('fin-hypergrid-themes'));
```
And to consume a registered theme:
```js
Hypergrid.applyTheme('candy'); // apply the Candy theme as a "global theme" for grid instances
myGrid.applyTheme('dark-side'); // apply the Dark-Side them as a "local theme" overlaid on the global theme
```
See the [README](https://github.com/fin-hypergrid/themes/blob/master/README.md) for details and some more examples.


## Miscellaney

* Added the missing (though non-essential) `return`s to `setCellProperties` and `addCellProperties `.
* `package.json`
   * `chai` was erroneously being included as a dependency (!); it is now a dev-dependency. (No biggie since there were no references to it.)
   * Updated `mustache` to version 2.3 to avoid reported vulnerability (#638 ).
* Moved and renamed Hypergrid.js
The main file, previously `./src/Hypergrid.js` is now in its own folder and has been renamed to `./src/Hypergrid/index.js`. Several files required only by this one have also been moved into that folder (`events.js`, `selections.js`, `themes.js`).
* Renamed build file entry point from `index.js` to `build.js` as this is more descriptive and it is never actually `require`d anywhere.
* Wrapped mix-in exports in a `mixin` property.
* Added `require('finbars')` to `Hypergrid.modules.scrollbar` which is how Hypergrid now references it internally. This makes `finbars` overridable while at the same time accessible as an external module — albeit with a pseudonym — as `require('scrollbar').

## Deprecated documents
Following 3.0.0-related documents discussed proposals for updating the data model and are now obsolete.
* ~_Proposal for slimmed down data model_ (Issue #614)~ _(closed)_
* The ~[_Data source interface spec (proposed)_](https://github.com/fin-hypergrid/core/wiki/Data-source-interface-spec-(proposed))~ wiki page is now obsolete. _(gutted; now refers reader to [`dataModelAPI`](https://fin-hypergrid.github.io/core/3.0.0-alpha/doc/dataModelAPI.html) page)_
