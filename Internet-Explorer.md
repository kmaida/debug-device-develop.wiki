# Internet Explorer
## UA Detection
Detect user agent for all versions of IE, including those masquerading as Mozilla (IE11 and IE12).

_This should be placed in the `head` of the document, before the stylesheets are called._
```
// Detect IE
// returns version of IE or false, if browser is not Internet Explorer

var detectIE = function() {
    var ua = window.navigator.userAgent,
        msie = ua.indexOf('MSIE ');

    if (msie > 0) {
        // IE 10 or older => return version number
        return parseInt(ua.substring(msie + 5, ua.indexOf('.', msie)), 10);
    }

    var trident = ua.indexOf('Trident/');
    if (trident > 0) {
        // IE 11 => return version number
        var rv = ua.indexOf('rv:');
        return parseInt(ua.substring(rv + 3, ua.indexOf('.', rv)), 10);
    }

    var edge = ua.indexOf('Edge/');
    if (edge > 0) {
       // IE 12 => return version number
       return parseInt(ua.substring(edge + 5, ua.indexOf('.', edge)), 10);
    }

    // other browser
    return false;
};

// if detectIE() is not false, add classes "ie" and "ie[version number]" to the HTML tag
var ieVersion = detectIE();

if (ieVersion) {
    var ieClass = ' ie ie' + ieVersion;
    document.getElementsByTagName('html')[0].className += ieClass;
}
```

## IE8

### Does not support CORS well
This can cause issues with things like Angular $http or standard AJAX calls to an external domain, even if the domain is setup to allow for cross-origin access.

### Does not support Date.parse()
Write a custom function to parse dates (beware of separators and formatting, modify the function appropriately for the format of dates used!)

```
function(dateStr) {
    var dateArr = dateStr.split('/');
    return new Date(dateArr[0], dateArr[1] - 1, dateArr[2]);
}
```

### Does not support .filter()
If a lot of JSON parsing is required, recommend using lodash and _.where()

### Does not support .indexOf()
[http://stackoverflow.com/questions/3629183/why-doesnt-indexof-work-on-an-array-ie8](http://stackoverflow.com/questions/3629183/why-doesnt-indexof-work-on-an-array-ie8) Add the following to add support for IE8:

```
if (!Array.prototype.indexOf) {
    Array.prototype.indexOf = function(elt /*, from*/)
    {
        var len = this.length >>> 0;
        var from = Number(arguments[1]) || 0;

        from = (from < 0) ? Math.ceil(from) : Math.floor(from);

        if (from < 0) { from += len; }

        for (; from < len; from++) {
            if (from in this && this[from] === elt) {
                return from;
            }
        }
        return -1;
    };
}
```

## IE11

### Firefox and IE11 use subpixels
This can cause wrapping/dropping issues when dynamically-calculated box model dimensions aren't rounded up. Webkit does not have this issue.