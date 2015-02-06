# Android
```
var ua = navigator.userAgent.toLowerCase(),
    android = ua.indexOf('android') > -1;

if (android) {
    document.getElementsByTagName('html')[0].className += " android";
}
```
### Rounded corners not trimming children
Add the rounded corners to all child elements.

***
## Android 2.3 (Gingerbread)
```
if (android) {
    var isGingerbread = /android 2\.3/i.test(ua);

    if (isGingerbread) {
        document.getElementsByTagName('html')[0].className += " gingerbread";
    }
}
```

### Broken unicode characters
Related to code linebreaks, usually between inline tags (remove linebreaks to fix this).

***
## Android 4.1-4.3 (Jelly Bean)
```
if (android) {
    var androidversion = parseFloat(ua.slice(ua.indexOf('android')+8));

    if (androidversion >= 4.1 && androidversion < 4.4) {
        document.getElementsByTagName('html')[0].className += " jellybean";
    }
}
```

### @font-face fonts don't work on some or all elements
[http://stackoverflow.com/questions/20890489/font-face-declarations-dont-work-in-android-4-3-internet-browser](http://stackoverflow.com/questions/20890489/font-face-declarations-dont-work-in-android-4-3-internet-browser) Serve only SVG to mobile devices using media queries.

```
@media only screen and (max-width: 320px), screen and (max-device-width: 720px) and (orientation:portrait), screen and (max-device-width: 1280px) and (orientation:landscape) {
    @font-face {
        font-family: 'RobotoCondensedBold';
        src: url('../fonts/roboto/RobotoCondensed-Bold-webfont.svg#roboto_condensedbold') format('svg');
        font-weight: normal;
        font-style: normal;
    }
}
```

### Styling (border, border-radius) on `select` elements removes native styling arrows
Apply styling only if NOT Jelly Bean (there is no way to reset styles back to initial for Jelly Bean once they've been declared)

### Border radius shorthand doesn't work
Must define border-radius by individual properties `border-radius: topLeft topRight bottomRight bottomLeft`