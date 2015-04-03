# Chrome (Webkit)

### JS window width calculations don't match media queries
There is about a 25px-ish discrepancy between media queries and JS-calculated widths due to the scrollbar in Chrome and other webkit browsers. 

This can be fixed by using matchMedia with fallbacks for other browsers (that do not support matchMedia but also do not have this problem).

matchMedia polyfill for other browsers: [matchMedia](https://github.com/paulirish/matchMedia.js/blob/master/matchMedia.js)

```
function getViewFormat() {
    var win = window,
        matchMediaSupported = (win.matchMedia || win.msMatchMedia),
        viewport;

    if (matchMediaSupported) {
        // matchMedia is supported
        viewport = win.matchMedia('(min-width: 641px)').matches ? 'large' : 'small';
    } else {
        // matchMedia is not supported
        viewport = $(win).width() > 640 ? 'large' : 'small';
    }

    return viewport;
}
```
