<small>

NOTICE|
:-:|
This document is still a|
**Work-in-Progress**|
as of 2/26/2018|

</small>

## Contents

The main features of the 3.0.0 release are:
* [Data model](#data-model)
  * [Externalized data model](#externalized-data-model)
  * [Data model events](#data-model-events)
* [Schema](#schema)
  * [Schema dictionary](#schema-dectionary)
* [Properties](#Properties)
  * [Row properties](#row-properties)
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

### Externalized data model

In addition to codifying the data source interface, the data source module is now fully externalized with a black-box interface with minimal requirements. Hypergrid makes no assumptions about the data source's design or implementation details, just so long as it conforms to the minimum interface.

The data source can now be specified as an option to the DataModel constructor (which can come from the behavior constructor (which can come from the Hypergrid constructor)).

See [_Data source interface spec (proposed)_](https://github.com/fin-hypergrid/core/wiki/Data-source-interface-spec-(proposed)) (a wiki) for details.

### Data model events

## Properties

### Row properties

### Property layering

### Row & cell property storage
Row and cell properties are row-specific things that necessarily parallel the row data (as "row metadata" or simply "metadata"). The metadata can be stored in the data rows themselves or in a separate parallel data structure. Storing it with the data rows makes it especially convenient to persist the metadata along with the actual row data.

See the [_Row and cell properties as metadata_](https://github.com/fin-hypergrid/core/wiki/Row-and-cell-properties-as-metadata) wiki for details.

## Modules
### Module hooks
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


#### New method: `registerThemeCollection()`
Registers a whole hash of themes all at once. Just a one liner with a loop.

### Grid `theme` setter

### Removing themes

### Captured polymer themes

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
* The ~[_Data source interface spec (proposed)_](https://github.com/fin-hypergrid/core/wiki/Data-source-interface-spec-(proposed))~ wiki page is now obsolete. _(gutted)_
