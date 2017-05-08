**_[THIS PAGE IS UNDER CONSTRUCTION. Expected release date for final draft is EOD 5/8/17.]_**

This wiki discusses apply a _grid theme_ (or _skin_) to a Hypergrid.

> **Advisory:** A good understanding of the Hypergrid properties hierarchy helps in understanding how themes work. The reader is urged to give the [_Grid Properties_](Grid-Properties) wiki a thorough read before proceeding!

### What is a theme?

A grid theme is a collection of style properties that give the grid a particular appearance.

Themes may contain only grid-level properties. Although individual columns and cells cannot be "themed," they can of course be styled by setting specific properties on the appropriate objects, or by calling `loadState` with a state object containing a `columns` property and/or a `cells` property (see the [_Persisting Grid State_](Persisting-Grid-State) wiki).

### Applying themes

The grid method `applyTheme` is called to apply a theme to an existing grid at any time:

```javascript
var grid = new Hypergrid;
...
var myTheme = { ... };
grid.applyTheme(myTheme); // apply a theme literal
```

Themes can also be specified in a grid state object (see [_Persisting Grid State_](Persisting-Grid-State)), loaded along with the rest of the grid state at grid instantiation:

```javascript
var state = { ..., theme: myTheme, ... }; // as literal
var grid = new Hypergrid({ state: state }); // at grid instantiation
grid.loadState(state); // or later, after instantiation
```

### Registering themes

As of **Hypergrid v1.4.3**, themes can also be registered and thereafter referred to by name. For example, to register your theme under the name "darkness":

```javascript
Hypergrid.registerTheme('darkness', myTheme);
grid.applyTheme('darkness'); // apply a registered theme by name
```

Registering a theme multiple times under different names creates synonyms:

```javascript
Hypergrid.registerTheme('darkness', myTheme);
Hypergrid.registerTheme('nighttime', myTheme);
```

Embedding a name in the theme definition makes it easily identifiable later:

```javascript
console.log('Current theme is', grid.properties.themeName);
```

Themes with embedded names can be registered without specifiying a name in the `registerTheme()` call:

```javascript
var myTheme = { themeName: 'darkness', ... };
Hypergrid.registerTheme(myTheme); // register using embedded name
grid.applyTheme('darkness');
```

To successfully register a theme it must have a name, one way or another.

If your theme has an embedded name _and_ you specify a name to `registerTheme`, the name in the call will override the embedded name:

```javascript
var myTheme = { themeName: 'darkness', ... };
Hypergrid.registerTheme('dark-knight', myTheme);
grid.applyTheme('dark-knight');
```

### Global themes

Hypergrid supports a global theme, _applied to all grid instances._

The global theme is simply the settings of the various style properties in the `defaults` layer. To apply a theme globally, simply call `applyTheme` on the prototype:

```javascript
Hypergrid.prototype.applyTheme(myTheme);
```

Note that a grid instance's own theme (if one has been applied) overrides the global theme. To revert a grid to the global theme, remove its local theme (see next section).

### Removing a theme

To remove a grid theme, call `applyTheme` with no parameters (or with an empty object):

```javascript
grid.applyTheme();
```

This will reveal the underlying default styles (or global theme, if one has been applied).

To remove the global theme and restore the defaults Hypergrid ships with:

```javascript
Hypergrid.prototype.applyTheme();
```

This applies the theme (`Hypergrid.themes.default`) to the defaults layer, thereby restoring it to its original state.

### What's in a theme (creating a custom theme)

This section discusses the properties that comprise a theme. Themes can be hand-crafted using the information in this section. Alternatively, you can use the [themer](openfin.github.io/fin-hypergrid-themer) app, a [WYSIWYG](http://whatis.techtarget.com/definition/WYSIWYG-what-you-see-is-what-you-get) Hypergrid theme editor (to be released concurrent with Hypergrid v1.4.3, or very soon thereafter).

Properties typically included in a theme are those that affect the look of the grid:

* `color`
* `backgroundColor`
* 
* `halign`

Because the theme properties layer sits on top of the defaults layer, individual theme properties supersede default properties of the same name. Because defaults can be altered by an application (such as by applying a global theme), when designing a theme, do not depend on any default values and include _all_ of style properties listed above (even if doing so seems redundant). To reinforce this best practice, the themer app displays undesireable colors (various shades of magenta) for all color properties until you specify overrides.