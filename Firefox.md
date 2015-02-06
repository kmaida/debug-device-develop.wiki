# Firefox

### Firefox on OSX doesn't support H.264 .mp4
Use something like [video.js](http://www.videojs.com/) for fallback support.

### Firefox and IE11 use subpixels
This can cause wrapping/dropping issues when dynamically-calculated box model dimensions aren't rounded up. Webkit does not have this issue.

### Mac: doesn't obey tabindex for keyboard navigation
[http://stackoverflow.com/questions/3846868/why-wont-tabindex-work-with-firefox](http://stackoverflow.com/questions/3846868/why-wont-tabindex-work-with-firefox), [http://www.coolweblog.com/bilodeau/archives/001931.html](http://www.coolweblog.com/bilodeau/archives/001931.html) This is a user settings issue, not something that can be fixed via development. User must change their system-wide preferences via: `Apple Menu` > `System Preferences` > `Keyboard` > `Shortcuts`; at the bottom under `Full Keyboard Access` choose `All controls`.