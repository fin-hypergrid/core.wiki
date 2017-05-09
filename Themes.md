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

This grid property is provided so that a theme can be specified in a grid state object (see [_Persisting Grid State_](Persisting-Grid-State)), loaded along with the rest of the grid state properties:

```javascript
var state = { ..., theme: myTheme, ... };
var grid = new Hypergrid({ state: state }); // either at grid instantiation...
grid.loadState(state); // ...or later, after instantiation
```

### Theme registry

As of **Hypergrid v2.0.0**, themes can also be registered and thereafter referred to by name.

There is a single global theme registry in `Hypergrid.themes`, a simple hash of themes by name. This is a shared property, accessible by all grid instances. This object is typically accessed indirectly via:
* **To register a theme:**
The `Hypergrid.registerTheme` method.
* **To set a grid instance's theme:**
The string overload of the `grid.applyTheme` method and the `grid.properties.theme` setter.
* **To set a global theme for all grid instances:**
The string overload of the `Hypergrid.applyTheme` method and the `Hypergrid.theme` setter.

#### Registering a theme

To register your theme under the name "darkness" (for example) for subsequent reference by all grid instances:

```javascript
Hypergrid.registerTheme('darkness', myTheme); // register a theme
// or:
grid.properties.theme = 'darkness'; // apply a registered theme by name
```

The `applyTheme` grid method has a string overload that takes a registered theme name:

As pointed out above, this serves the purpose of allowing a theme to be specified _by name_ in grid state object:

```javascript
var state = { ..., theme: 'darkness', ... };
```

(Of course, any reference to a theme by name requires it have been previously registered.)

#### Embedded names

Themes can be named or anonymous. To name a theme, simply define its `themeName` (string) property.

Embedding a name in a theme definition makes the theme easily identifiable later on:

```javascript
console.log('Current theme is', grid.theme.themeName);
```

The value returned by `grid.theme.themeName` will be one of:
1. The name of the grid instance's applied theme (the original name, never an alias);
2. `undefined` when the grid instance's applied theme was anonymous; or
3. the global theme name when the grid's theme is undefined (_i.e., when the grid instance has no theme applied to it, or a previously applied theme has been removed). This will be `'default'` when no global theme has been applied or the global theme has been removed.

Note that `grid.properties.theme` will generally also return the theme name, although it differs subtly from `grid.theme.themeName` in that it will never return `'default'`; and under certain circumstances it will return the theme object itself. The reason for this is that this property is engineered for persisting state. Specifically, it returns:
1. The registered theme name
2. `undefined` when theme is undefined (which is excluded entirely by JSON.stringify); or
3. the theme object otherwise.

It is the application developer's responsibility to make sure the required themes are registered when the state is reloaded later.

The two properties will 

Themes with embedded names can be registered without specifying a name in the `registerTheme()` call:

```javascript
var myTheme = { themeName: 'darkness', ... };
Hypergrid.registerTheme(myTheme); // register using embedded name
// or:
grid.properties.theme = 'darkness';
```

To successfully register a theme it must either have an embedded name _or_ be named upon registration. If your theme has both an embedded name _and_ a name specified to `registerTheme`, the name in the call will override the embedded name:

```javascript
var myTheme = { themeName: 'darkness', ... };
Hypergrid.registerTheme('dark-knight', myTheme);
// or:
grid.properties.theme = 'dark-knight';
```

#### Theme aliases

Registering a theme multiple times under different names creates aliases (synonyms):

```javascript
Hypergrid.registerTheme('darkness', myTheme);
Hypergrid.registerTheme('nighttime', myTheme);
```

If the theme being registered doesn't already have an embedded name, the name given in the `registerTheme` call is embedded.

#### Theme library

We plan to create a small library of themes in {@link https://openfin.github.com/fin-hypergrid-themes/themes}. When available, these themes can be pulled in with the following one-liner:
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

### What's in a theme (creating a custom theme)

This section discusses the properties that comprise a theme. Themes can be hand-crafted using the information in this section. Alternatively, you can use [themer](openfin.github.io/fin-hypergrid-themes), a [WYSIWYG](http://whatis.techtarget.com/definition/WYSIWYG-what-you-see-is-what-you-get) Hypergrid theme editor (to be released concurrent with Hypergrid v2.0.0, or very soon thereafter).

Properties typically included in a theme are those that affect the look of the grid:

* `color`
* `backgroundColor`
* `halign`

Because the theme properties layer sits on top of the defaults layer, individual theme properties supersede default properties of the same name. Because defaults can be altered by an application (such as by applying a global theme), when designing a theme, do not depend on any default values and include _all_ of style properties listed above (even if doing so seems redundant). To reinforce this best practice, the themer app displays undesireable colors (various shades of magenta) for all color properties until you specify overrides.