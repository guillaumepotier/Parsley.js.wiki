* Removing jQuery as a requirement *

The idea is to offer the user the choice of either accessing the DOM using `jQuery` or `native`.

** Changes to the API **
In `jQuery` mode, all `$something` continue referring to jQuery sets, and selectors (e.g. `inputs`, `excluded`, ...) refer for jQuery selectors. In `native` they refer to a DOM element (or array of DOM elements) and HTML5 selectors respectively. While these are often compatible, jQuery supports more pseudo selectors as well as custom selectors.

Similarly, in `jQuery` mode, Ajax options refer to jQuery options, while in `native` mode, they refer to [fetch](https://developer.mozilla.org/en/docs/Web/API/Fetch_API) options.

** Implementation **
1) Create a `DOMInterface` class to be used to access the DOM & Ajax.
2) Locate all current uses of `jQuery` and either replace them with ES6 calls (e.g. loops) or CSS (animations, see #777) or else move them to `DOMInterface`. 
3) Implement `DOMInterface` for `native` mode.
4) Update documentation
