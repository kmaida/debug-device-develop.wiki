# Modernizr Issues

* [Modernizr](http://www.modernizr.com)
* [GitHub](https://github.com/Modernizr/Modernizr)

Browser feature detection; v3 is in the works, but v2 has several issues. Numerous issues documented at [Modernizr: Issues](https://github.com/Modernizr/Modernizr/issues)

### Chrome (on Windows 8): gives false negative for transforms3d support
[https://code.google.com/p/chromium/issues/detail?id=129004](https://code.google.com/p/chromium/issues/detail?id=129004)

```
// jQuery required
var ua = navigator.userAgent.toLowerCase(),
    chrome = ua.lastIndexOf('chrome/') > 0;

if (chrome) {
    var chromeversion = ua.substr(ua.lastIndexOf('chrome/') + 7, 2);
    if (chromeversion >= 12 && $html.hasClass('no-csstransforms3d')) {
        $(html)
            .removeClass('no-csstransforms3d')
            .addClass('csstransforms3d');
    }
}
```

### IE10: Flexbox support detection not accurate (false positive)
Change Modernizr core to use the following check for `flex-box`:

```
return testPropsAll('flexBasis', '1px', true);
```

### IE10: 3D transform `preserve-3d` is unsupported
[https://github.com/Modernizr/Modernizr/pull/999](https://github.com/Modernizr/Modernizr/pull/999) Can use the following self-invoking function to detect support:

```
(function getPerspective(){
    var element = document.createElement('p'),
        html = document.getElementsByTagName('HTML')[0],
        body = document.getElementsByTagName('BODY')[0],
        propertys = {
            'webkitTransformStyle':'-webkit-transform-style',
            'MozTransformStyle':'-moz-transform-style',
            'msTransformStyle':'-ms-transform-style',
            'transformStyle':'transform-style'
        };

    body.insertBefore(element, null);

    for (var i in propertys) {
        if (element.style[i] !== undefined) {
            element.style[i] = "preserve-3d";
        }
    }

    var st = window.getComputedStyle(element, null),
        transform = st.getPropertyValue("-webkit-transform-style") ||
                    st.getPropertyValue("-moz-transform-style") ||
                    st.getPropertyValue("-ms-transform-style") ||
                    st.getPropertyValue("transform-style");

    if(transform!=='preserve-3d'){
        html.className += ' no-preserve3d';
    } else {
        html.className += ' preserve3d';
    }
    document.body.removeChild(element);

})();
```