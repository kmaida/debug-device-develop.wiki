# Angular JS

* [Angular JS](http://www.angularjs.org)
* [Angular JS Modules](https://code.angularjs.org/1.4.6/) _replace version number in URL if needed_
* [Angular JS API Docs](https://docs.angularjs.org/api)

***
## Tips and How-tos:

For general formatting, please refer to the [Angular Styleguide](https://github.com/johnpapa/angular-styleguide) by John Papa.

### Animating `ng-if`
[https://gist.github.com/kmaida/91affeee4fabbce74ff4](https://gist.github.com/kmaida/91affeee4fabbce74ff4) Use with `ngAnimate` module that relies on CSS classes to perform animations.

### Adding an empty selection to `select` elements

```
<select id="someId"
	name="someName"
	ng-options="item as item for item in someItems"
	ng-model="someItemModel">
	<option value="">None</option>
</select>
```

### Using query strings, aka "search"
[http://stackoverflow.com/questions/17513093/how-can-i-set-a-query-parameter-in-angularjs-without-doing-a-route](http://stackoverflow.com/questions/17513093/how-can-i-set-a-query-parameter-in-angularjs-without-doing-a-route)

```
// given url http://example.com/#/some/path?foo=bar&baz=xoxo
var searchObject = $location.search();
// => {foo: 'bar', baz: 'xoxo'}

// set foo to 'yipee'
$location.search('foo', 'yipee');
// => $location
```

### Filters / Sorting

#### `startFrom` filter (useful with `limitTo`)
[https://gist.github.com/kmaida/781b2b63d75a678124d2](https://gist.github.com/kmaida/781b2b63d75a678124d2)

`<div ng-repeat="item in items | startFrom:1 | limitTo:items.length-2">`

#### How to use filters in a controller
[http://stackoverflow.com/questions/14302267/how-to-use-a-filter-in-a-controller/14303362#14303362](http://stackoverflow.com/questions/14302267/how-to-use-a-filter-in-a-controller/14303362#14303362)

##### Using `orderBy` in a controller
[http://stackoverflow.com/a/18541312](http://stackoverflow.com/a/18541312) Inject `$filter` and use `$scope.array = $filter('orderBy')($scope.array, 'propertyToOrderBy');`

#### Sorting a single-dimensional array by value
[https://gist.github.com/kmaida/10aeb3942221eb940a95](https://gist.github.com/kmaida/10aeb3942221eb940a95) In order to sort an array `["item", "item2", etc]` by value (string or primitive), create an orderBy function that simply returns the value:

```
$scope.orderByValue = function(value) {
    return value;
}
```

Use that function as `orderBy`:

```
ng-repeat="item in items | orderBy:orderByValue"
```

#### Use filter instead of `$sce.trustAsHtml` in controllers
[https://gist.github.com/kmaida/10f218a0ca94edbd1d0a](https://gist.github.com/kmaida/10f218a0ca94edbd1d0a)

Filter:
```
myApp.filter('trustAsHTML', ['$sce', function($sce){
    return function(text) {
        return $sce.trustAsHtml(text);
    };
}]);
```

HTML:
```
ng-bind-html="string | trustAsHTML"
```

#### `noWidows` filter
[https://gist.github.com/kmaida/278ed44956df572837c8](https://gist.github.com/kmaida/278ed44956df572837c8) Puts a non-breaking space between the last two words ensuring that at least two words are together on the last line. This relies on inserting `&nbsp;`, so it requires the use of `ng-bind-html` and `trustAsHTML` and will not work on standard interpolated text.

Filter:
```
myApp.filter('noWidows',function(){
	return function(input){
		var wordArray = input.split(' ');

		if (wordArray.length > 1) {
			wordArray[wordArray.length - 2] += '&nbsp;' + wordArray[wordArray.length - 1];
			wordArray.pop();

			return wordArray.join(' ');
		} else {
			return input;
		}
	};
});
```

HTML: 
```<p ng-bind-html="content | noWidows | trustAsHTML"></p>```

### Whitelist subdomains in config
```
var urlDomain = window.location.hostname.replace('www.', '');

app.config('$sceDelegateProvider', function($sceDelegateProvider) {
    $sceDelegateProvider.resourceUrlWhitelist([
        'self',
        'http://*.' + urlDomain + '/**'
    ]);
});
```

### Working with promises in `$http`

Some general information about error handling in promises is available here: [Promises and Error Handling](http://making.change.org/post/69613524472/promises-and-error-handling)

Angular-specific information is here: [http://stackoverflow.com/questions/12505760/processing-http-response-in-service](http://stackoverflow.com/questions/12505760/processing-http-response-in-service)

**Service:**

The following code specifically manages failed `$http` `GET` calls returning `string` as response data instead of throwing a 404.
```
this.getUser = function() {
    return $http
        .get('/api/me')
	.then(function(response) {
	    if (typeof response.data === 'object') {
	    	return response.data;
	    } else {
	        throw new Error('retrieved data is not typeof object.');
	    }	
	);
};
```

**Calling the service:**
```
userData.getUser().then(_getUserSuccess, _getUserError);
```

### Using route parameters with `routeResolve`

Route:
```
.when('/work/:slug', {
	templateUrl: 'ng-app/pages/work-detail/WorkDetail.view.html',
	controller: 'WorkDetailCtrl',
	controllerAs: 'wd',
	resolve: {
		resolveWorkDetail: resolveWorkDetail
	}
})
```

Resolve function:
```
resolveWorkDetail.$inject = ['JSONData', '$route'];
function resolveWorkDetail(JSONData, $route) {
	return JSONData.getWebWorkDetail($route.current.params.slug);
}
```

### Custom form validation directives

HTML:
```
<textarea ng-model="emailInfo.commentOrQuestion" max-char-count="255" name="question" ng-trim="false" required></textarea>
```

JS (simplified example, not Styleguide-safe):
```
angular.module('myApp').directive('maxCharCount', function($compile){
	return {
		restrict: 'A',
		require: 'ngModel',
		scope: {
			maxCharCount: '=',
			ngModel: '='
		},
		link: function($scope, $element, $attrs, ngModel){
			// add character counter to DOM
			var $p = angular.element('<p class="remainingCharCount" ng-bind="maxCharCount - valLen" ng-class="{invalid: valLen > maxCharCount}" />');
			$p.insertAfter($element);
			$compile($p)($scope);

			/**
			 * $watch ngModel for changes to update remaining character count
			 */
			$scope.$watch('ngModel', function(newVal, oldVal) {
				if (newVal && ngModel.$modelValue) {
					$scope.valLen = ngModel.$modelValue.length;
				} else {
					$scope.valLen = 0;
				}
			});

			/**
			 * Is the value valid for 'manualMax'?
			 *
			 * @param value {string}
			 * @returns {string} value
			 * @private
			 */
			function _valueValid(value) {
				var _isValid;

				if (value !== undefined && value !== null) {
					_isValid = value.length <= $scope.maxCharCount;
				} else {
					_isValid = true;
				}

				ngModel.$setValidity('manualMax', _isValid);
				return value;
			}

			// validation: DOM -> model
			ngModel.$parsers.unshift(_valueValid);

			// validation: model -> DOM
			ngModel.$formatters.unshift(_valueValid);
		}
	}
});
```

***
## Debugging

### ng-cloak doesn't prevent FOUC
[http://briantree.se/quick-tip-15-fix-ng-cloak-flicker-angularjs/](http://briantree.se/quick-tip-15-fix-ng-cloak-flicker-angularjs/) The Angular JavaScript isn't loading quick enough to have the styles take effect. Add the following styles to the main stylesheet:

```
[ng\:cloak],
[ng-cloak],
[data-ng-cloak],
[x-ng-cloak],
.ng-cloak,
.x-ng-cloak {
    display: none !important;
}
```

### Error: Unknown provider: aProvider <- a
Something went wrong with injections being mangled during minification. Make sure code uses `function.$inject = [ ];` notation to prevent mangling.

### Page doesn't autoscroll to top on route change
[http://stackoverflow.com/questions/21055952/changing-route-doesnt-scroll-to-top-in-the-new-page](http://stackoverflow.com/questions/21055952/changing-route-doesnt-scroll-to-top-in-the-new-page) `ng-view autoscroll="true"`

### Inputs have `ng-trim` turned on by default
Add `ng-trim="false"` attribute to inputs if want whitespace characters to trigger `$watch`.

### JS doesn't know when DOM is complete
Use a `repeat-complete` directive, ie: [http://www.nodewiz.biz/angular-js-final-callback-after-ng-repeat/](http://www.nodewiz.biz/angular-js-final-callback-after-ng-repeat/)

Directive:
```
myApp.directive('repeatComplete', ['$timeout', function($timeout) {
    return function(scope, element, attrs) {
        if (scope.$last) $timeout(function(){
            scope.$emit('onRepeatLast', element, attrs);
        }, 1);
    };
}])
```

Controller:
```
$scope.$on('onRepeatLast', function(scope, element, attrs){
    // do stuff when repeat is completed
});
```

Template:
```
ng-repeat="record in records" repeat-complete
```

### Internet Explorer: bindings and calculations don't work in normal `style` attributes
Use `ng-style` instead and pass an object of CSS properties. See [http://stackoverflow.com/questions/13716993/angularjs-expression-not-working-within-style-attribute-on-ie8](http://stackoverflow.com/questions/13716993/angularjs-expression-not-working-within-style-attribute-on-ie8) and [http://code.angularjs.org/1.0.6/docs/api/ng.directive:ngStyle#comment-928097983](http://code.angularjs.org/1.0.6/docs/api/ng.directive:ngStyle#comment-928097983)

`ng-style="{ width: progress + '%' }"`

### Cannot sort an Object in ng-repeat using orderBy
While `ng-repeat` allows you to iterate over an Object, it just sorts alphabetically by key (unless you pass a custom sort function to orderBy). To fix, create an array of objects to use for the `ng-repeat` item.

***
## Useful Plugins / Modules

### [Awesome Angular List](https://github.com/gianarb/awesome-angularjs)
Aggregated AngularJS resources from around GitHub.

### [Angular Chosen](https://github.com/localytics/angular-chosen)
Custom `select` directive that allows [jQuery Chosen](https://harvesthq.github.io/chosen/) to be used with Angular JS. (Still need to include the Chosen jQuery plugin as well as inject the `localytics.directives` into  app.)

### [ngModelOptions](https://github.com/fergaldoyle/modelOptions)
Enables `ng-model-options` for Angular 1.2 (1.3 ships with this feature).

### [ngInfiniteScroll](http://binarymuse.github.io/ngInfiniteScroll/)
Implement infinite scroll in Angular (supports using preloaded data or AJAX calls for additional data on scroll).

### [Angular mediaCheck](https://github.com/kmaida/angular-mediaCheck)
Demo available at [http://dev.kim-maida.com/angular-mediaCheck/demo/](http://dev.kim-maida.com/angular-mediaCheck/demo/)

### [Angular Custom Inputs](https://github.com/kmaida/angular-custom-inputs)
Directives for custom-styleable checkbox and radio inputs.