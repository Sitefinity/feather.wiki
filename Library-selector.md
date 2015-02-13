_Feather_'s _Library selector_ enables you to display the existing libraries from your website. [Sitefinity libraries](http://docs.sitefinity.com/overview-libraries) are used to manage media content such as images, videos and documents. In addition, this selector provides you with the functionality to retrieve the selected item. For more detailed information on selectors in _Feather_, see [Use a single content item selector](Use-a-single-content-item-selector).  

The following image below shows a library selector:

![Image title](Documentation/Images/librarySelector.png)

**NOTE**: Currently the _Library selector_ supports only _images_. The use of _videos_ and _documents_ is planned for a future release. For more information on when a specific feature is going to be available you can check the [Project progress](http://projectfeather.sitefinity.com/#/progress) page.

### Adding a library selector

This tutorial demonstrates how to add a _Library selector_ in a widget designer's view. For more information on how to use a selector outside of a widget desinger, see [Use content selectors outside of a widget designer's view](Use-content-selectors-outside-of-a-widget-designer's-view).

To add a _Library selector_:

1. In your **DesignerView.YourView.json** file you have to add a **scripts **array. The content of the file should be similar to:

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

    **NOTE:** For more information on the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

2.	In your **designerview-yourview.js** place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```

3.	In your **DesignerView.YourView.cshtml** place the following element where you want tor render the _Library selector_:

    ```html
<sf-list-selector 
        sf-library-selector 
        sf-media-type="images" 
        sf-selected-item-id="selectedLibraryId" 
        sf-selected-item="selectedLibrary" 
        sf-provider="provider"/>
    ```
The **sf-media-type** attribute sets the required media type to _images_, _videos_ or _documents_. This is an optional attribute and by default its value is set to _images_.  
You use the **sf-selected-item** and **sf-selected-item-id** attributes to access the selected value. If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).  
Use the **sf-provider** attribute to specify with which provider you want to work. The attribute value must be a property in your scope that contains the name of the provider.

### Getting or setting the selected item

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

In the code above, you use the **propertyService** to load the properties from the widget. Next, you create a scope property to hold the value of the _selectedLibraryId_ and _selectedLibrary_. Finally you subscribe for any changes in the scope.
    