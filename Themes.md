## _THIS PAGE NEEDS TO BE EXPANDED:<br>&bull; The last section creating a custom theme) requires expansion._

This wiki discusses applying a _grid theme_ (or _skin_) to a Hypergrid; removing a theme; and registering and persisting themes.

> **Advisory:** A good understanding of the Hypergrid properties hierarchy helps in understanding how themes work. The reader is urged to give the [_Grid Properties_](Grid-Properties) wiki a thorough read before proceeding!

### What is a theme?

A grid theme is a collection of style properties that give the grid a particular appearance.

Themes may contain only grid-level properties. Although individual columns and cells cannot be "themed," they can of course be styled by setting specific properties on the appropriate objects, or by calling `loadState` with a state object containing a `columns` property and/or a `cells` property (see the [_Persisting Grid State_](Persisting-Grid-State) wiki).

### Applying themes

Use the `applyTheme` grid method to apply a theme to a grid at any time:

```javascript
var grid = new Hypergrid;
...
var myTheme = { ... };
grid.applyTheme(myTheme);
```

The grid property `grid.properties.theme` setter does the same thing:

```javascript
grid.properties.theme = myTheme;
```

> As of Hypergrid 3.0.0, there is also a `grid.theme` setter which does the same thing.

The `grid.properties.theme` setter is specifically provided so that a theme can be specified in a grid state object (see [_Persisting Grid State_](Persisting-Grid-State)), loaded along with the rest of the grid state properties:

```javascript
var state = {
    ..., // other properties
    theme: myTheme
};
var grid = new Hypergrid({ state: state }); // either at grid instantiation...
grid.loadState(state); // ...or later, after instantiation
```

Themes can be named or anonymous. Embedding a name in a theme definition makes the theme easily identifiable later on:

```javascript
console.log('Current theme is', grid.theme.themeName);
```

### Theme registry

As of **Hypergrid v2.0.0**, themes can also be registered and thereafter referred to by name.

There is a single global theme registry (`Hypergrid.themes`), accessible by all grid instances.

To register a theme:
* `Hypergrid.registerTheme(themeObject)` (object must have a `themeName` property)
* `Hypergrid.registerTheme(themeName, themeObject)` 
* `Hypergrid.registerThemes(themeObjectsCollection)`

In the second form, `themeName` parameter overrides `themeObject.themeName`. Similarly, in the third form, each key in `themeObjectsCollection` overrides its object's `themeName` property. When there is no such property, it is created using the parameter value or key.

To unregister a theme:
* `Hypergrid.registerTheme(themeName)`

To apply a registered theme to a specific grid instance:
* `grid.applyTheme(themeName)`
* `grid.properties.theme = themeName`
* `grid.theme = themeName` (as of 3.0.0)

To apply a registered them as the global theme:
* `Hypergrid.applyTheme(themeName)`
* `Hypergrid.theme = themeName`

Any reference to a theme _by name_ requires it to have been previously registered.


The value returned by `grid.theme.themeName` will be one of:
1. The name of the grid instance's applied theme (the original name, never an alias);
2. `undefined` when the grid instance's applied theme was anonymous; or
3. the global theme name when the grid's theme is undefined (_i.e., when the grid instance has no theme applied to it, or a previously applied theme has been removed). This will be `'default'` when no global theme has been applied or the global theme has been removed.

Note that `grid.properties.theme` will generally also return the theme name, although it differs subtly from `grid.theme.themeName` in that it will never return `'default'`; and under certain circumstances it will return the theme object itself. The reason for this is that this property is engineered for persisting state. Specifically, it returns:
1. `undefined` when theme is undefined (which is excluded entirely by `JSON.stringify`); else
2. theme name when the theme is registered; or
3. theme object when the theme is unregistered.

It is the application developer's responsibility to make sure the required themes are registered when the state is reloaded later.

To successfully register a theme it must either have an embedded name _or_ be named upon registration. If your theme has both an embedded name _and_ a name specified to `registerTheme`, the name in the call will override the embedded name:

```javascript
var myTheme = { themeName: 'darkness', ... };
Hypergrid.registerTheme('dark-knight', myTheme);
grid.properties.theme; // 'dark-knight'
```

#### Theme aliases

Registering a theme multiple times under different names creates aliases (synonyms):

```javascript
Hypergrid.registerTheme('darkness', myTheme);
Hypergrid.registerTheme('nighttime', myTheme);
```

#### Theme library

We plan to create a small library of themes. When available, these themes will be able to be pulled in with the following one-liner:
```javascript
Object.assign(Hypergrid.themes, require('fin-hypergrid-themes/themes'));
```

### Global themes

Hypergrid supports a global theme that affects all grid instances. The global theme is simply the settings of the various style properties in the `defaults` layer.

Note that even with a global theme applied, when a grid instance has its own them, that local theme will override the global theme. (To revert a grid instance to the global theme, [remove](#removing-a-theme) its local theme.

#### Applying a global theme

To apply a global theme:

```javascript
Hypergrid.applyTheme(myTheme); // apply a theme object
Hypergrid.applyTheme('darkness'); // apply a registered theme by name
// or:
Hypergrid.theme = myTheme;
Hypergrid.theme = 'darkness';
```

To determine the most recently applied global theme:

```javascript
console.log('Global theme is', Hypergrid.theme.themeName);
```

If no global theme has been applied, the above will return `'default'`.

### Removing a theme

To remove a grid theme, call `applyTheme` with no parameters (or with an empty object), or set `grid.properties.theme` likewise:

```javascript
grid.applyTheme(null); // or undefined or {}
// or:
grid.properties.theme = null;
```

This will reveal the underlying default styles (which may have been altered by applying a global theme).

To remove the global theme and restore the defaults Hypergrid ships with:

```javascript
grid.applyTheme(null); // or undefined or {}
// or:
Hypergrid.theme = null;
```

Under the covers, this just applies the `default` theme (`Hypergrid.themes.default` or `'default'`) to the defaults layer, thereby restoring it to its original state.

<!-- ### What's in a theme (creating a custom theme)

This section discusses the properties that comprise a theme. Themes can be hand-crafted using the information in this section. Alternatively, you can use [themer](http://openfin.github.io/fin-hypergrid-themes), a [WYSIWYG](http://whatis.techtarget.com/definition/WYSIWYG-what-you-see-is-what-you-get) Hypergrid theme editor (to be released concurrent with Hypergrid v2.0.0, or very soon thereafter).

Properties typically included in a theme are those that affect the look of the grid:

* `color`
* `backgroundColor`
* `halign`

Because the theme properties layer sits on top of the defaults layer, individual theme properties supersede default properties of the same name. Because defaults can be altered by an application (such as by applying a global theme), when designing a theme, do not depend on any default values and include _all_ of style properties listed above (even if doing so seems redundant). To reinforce this best practice, the themer app displays undesireable colors (various shades of magenta) for all color properties until you specify overrides. -->