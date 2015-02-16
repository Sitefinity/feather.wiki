The library selector enables you to display a list of all existing libraries in your website. You can use the selector in the frontend or backend of your site, for example, on a page or in a widget designer.

The following example demonstrates how to add a library selector in a widget designer's view. 

For information about how to use a selector on frontend pages, see [Use content selectors outside of a widget designer's view](Use-content-selectors-outside-of-a-widget-designer's-view). 

For more information about libraries, see [Libraries](http://docs.sitefinity.com/overview-libraries). 

For more detailed information about selectors in Feather,  see the basic principles of [using a content selector](Use-a-single-content-item-selector).

The following image is an example of a library selector:

![Image title](Documentation/Images/librarySelector.png)

**NOTE**: Currently the _Library selector_ supports only _images_. 
For information about development and availability of new features in Feather, check the [Project progress](http://projectfeather.sitefinity.com/#/progress) page.

#### Add a library selector

In this example, you add a _Library selector_ in a widget designer's view. 
To add the _Library selector_:

1. In the **DesignerView.YourView.json** file, add a **scripts **array. Thus, the file content should look similar to the following:

    ```json
{
    "priority": 1,
      "scripts": [
      "Mvc/Scripts/Angular/angular-resource.min.js",
      "client-components/selectors/common/sf-services.js",
      "client-components/selectors/common/sf-selectors.js",
      "client-components/selectors/common/sf-items-tree.js",
      "client-components/selectors/common/sf-list-selector.js",
      "client-components/selectors/common/sf-selected-items-view.js",
      "client-components/selectors/media/sf-media-service.js",
      "client-components/selectors/media/sf-library-selector.js"]
}
    ```

    **NOTE:** For more information about the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

2.	In the **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```

3.	In the **DesignerView.YourView.cshtml** file, place the following tag where you want to render the *Library selector*:

    ```html
<sf-list-selector 
        sf-library-selector 
        sf-media-type="images" 
        sf-selected-item-id="selectedLibraryId" 
        sf-selected-item="selectedLibrary" 
        sf-provider="provider"/>
    ```
In the code above, the **sf-media-type** attribute sets the required media type to _images_, _videos_ or _documents_. This is an optional attribute and by default its value is set to _images_.  
You use the **sf-selected-item** and **sf-selected-item-id** attributes to access the selected value. If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information about multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).  
Use the **sf-provider** attribute to specify the provider with which you want to work. The attribute value must be a property in your scope that contains the name of the provider.

#### Get and set the selected item

The values of the attributes are scope properties that you must add in your widgets controller:

<pre lang="c#"><code>
public string SelectedLibraryId
{
    get;
    set;
}

public string SelectedLibrary
{
    get;
    set;
}
</code></pre>

Add the following code in your designer's controller:

```js
designerModule.controller('YourViewCtrl', ['$scope', 'propertyService', function ($scope, propertyService) {
	propertyService.get()
		.then(function (data) {
			if (data) {
				$scope.properties = propertyService.toAssociativeArray(data.Items);
				$scope.selectedLibraryId = $.parseJSON($scope.properties.SelectedLibraryId.PropertyValue);
				$scope.selectedLibrary = $.parseJSON($scope.properties.SelectedLibrary.PropertyValue);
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
	$scope.$watch('selectedLibraryId', function (newValue, oldValue) {
		if (newValue) {
			$scope.properties.SelectedLibraryId.PropertyValue = JSON.stringify(newValue);
		}
	});
	$scope.$watch('selectedLibrary', function (newValue, oldValue) {
		if (newValue) {
			$scope.properties.SelectedLibrary.PropertyValue = JSON.stringify(newValue);
		}
	});
}]);
```

In the code above, you use the **propertyService** to load the properties from the widget. Next, you create a scope property to hold the value of the **selectedLibraryId** and **selectedLibrary**. Finally, you subscribe for any changes in the scope.
    