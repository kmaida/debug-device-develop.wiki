# iOS

```
var ua = navigator.userAgent.toLowerCase(),
    iOS = /(ipad|iphone|ipod)/g.test(ua);

if (iOS) {
    document.getElementsByTagName('html')[0].className += " iOS";
}
```

### Text size changes on orientation change
[http://stackoverflow.com/questions/2710764/preserve-html-font-size-when-iphone-orientation-changes-from-portrait-to-landsca](http://stackoverflow.com/questions/2710764/preserve-html-font-size-when-iphone-orientation-changes-from-portrait-to-landsca) Add the following to CSS:

`html { -webkit-text-size-adjust: 100%; }`

### Form fields auto-zoom when focused
Form field text must be 16px or greater, otherwise auto-zoom will be triggered

***
## iOS 8

### iPad - Too many CSS3 animations can overload memory
Using too many CSS3 animations / paints will overload memory and cause the site to reload over and over until it errors out.