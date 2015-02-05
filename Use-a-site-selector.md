The following sample demonstrates how to add a _Site selector_ in your widget designer. The _Site selector_ is used to select different sites defined in your Sitefinity application. For more information on how to use selectors in _Feather_, see [Use a single content items selector](Use-a-single-content-item-selector).

![Image title](Documentation/Images/SiteSelector.png)

### Adding a site selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/multi-site/sf-multi-site-service.js",
    "client-components/selectors/multi-site/sf-site-selector.js"
    ]
}
    ```

    **NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](List-of-selectors-scripts).

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the _Site selector_:

    ```html
<sf-site-selector sf-site="sfSite"></sf-site-selector>
    ```
**NOTE** If you don’t supply a value for the  _sfSite_ , the _Site selector_ selects the default Sitefinity backend site. In addition, if _Sitefinity_ is in _single site_ mode the _Site selector_ is not rendered. 

### Getting or setting the selected site

You can use the attributes **sf-site** to access the selected site. You must add the following property in your widget's MVC controller:

<pre lang="c#"><code>
public string Site
{
    get;
    set;
}
</code></pre>

Add the following code in your designer's controller:
```js
designerModule.controller('SettingsCtrl', ['$scope', 'propertyService', function ($scope, propertyService) {
	$scope.feedback.showLoadingIndicator = true;
	
	propertyService.get()
		.then(function (data) {
			if (data) {
				$scope.properties = propertyService.toAssociativeArray(data.Items);
				$scope.sfSite = $.parseJSON($scope.properties.Site.PropertyValue);
			}
		},
		function (data) {
			$scope.feedback.showError = true;
			if (data)
				$scope.feedback.errorMessage = data.Detail;
		})
		.finally(function () {
			$scope.feedback.showLoadingIndicator = false;
		});

	$scope.$watch('sfSite', function (newValue, oldValue) {
		if (newValue) {
			$scope.properties.Site.PropertyValue = JSON.stringify(newValue);
		}
	});
}]);
```
In the code above, you use the _propertyService_ to load the properties of your widget. Next, you create a scope property to hold the **Site** value. You can watch for any changes in the scope in order to update the widget properties. For more information on getting and setting the selected item see [Use a single content items selector](Use-a-single-content-item-selector#getting-or-setting-the-selected-item). 

The value of the **sf-site** attribute is the _sfSite_ scope property which has the following JSON structure:

 <pre lang="javascript"><code>
{"CultureDisplayNames" : [values],
 "Id" : [Guid],
 "IsAllowedConfigureModules" : [false/true],
 "IsAllowedCreateEdit" : [false/true],
 "IsAllowedSetPermissions" : false,
 "IsAllowedStartStop" : false,
 "IsDefault" : false,
 "IsDeleteable" : false,
 "IsOffline" : false,
 "Name" : "site2",
 "SiteMapRootNodeId" : [Guid],
 "SiteUrl" : [Url],
 "UIStatus" : "[Online/Offline]"}
</code></pre>