# Removing jQuery as a requirement
The idea is to offer the user the choice of either accessing the DOM using `jQuery` or `native`.

## Changes to the API
In `jQuery` mode, all `$something` continue referring to jQuery sets, and selectors (e.g. `inputs`, `excluded`, ...) refer for jQuery selectors. In `native` they refer to a DOM element (or array of DOM elements) and HTML5 selectors respectively. While these are often compatible, jQuery supports more pseudo selectors as well as custom selectors.

Similarly, in `jQuery` mode, Ajax options refer to jQuery options, while in `native` mode, they refer to [fetch](https://developer.mozilla.org/en/docs/Web/API/Fetch_API) options.

## Implementation
1. Create a `DOMInterface` class to be used to access the DOM & Ajax.
2. Go through all current uses of `jQuery` and either:
  1. replace with ES6 calls (e.g. `$.fn.each` => loop)
  2. replace with CSS (e.g. `fadeIn` => CSS animations, see #777)
  3. else move them to `DOMInterface`. This includes the way that promises are used to convert validator results and how they are combined
3. Implement `DOMInterface` for `native` mode.
4. Make the full test suite run twice, once with `jQuery`, once with `native`
5. Update documentation
