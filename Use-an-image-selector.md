The image selector enables you to display and retrieve one or several selected images. 

Using the image selector, you can:
* Select and deselect images
* Select one or multiple images
* Upload images by either selecting them from a list, or using drag and drop
* Search for images in the currently opened library or in all libraries
* Select the provider from which to retrieve images
* Filter images by _Libraries_, _Categories_, _Tags_, or _Dates_
* Sort images by _Title_, _Date created_, or _Date modified_

**NOTE**: You can change the image selector's behavior by editing the _Advanced_ settings. 

The images you select are kept in a scope **array** variable. The default template visualizes images using the **sfCollection** directive. For more information, see [Use a generic collection directive] (Use-a-generic-collection-directive). 

You can use the image selector in the frontend, as well as in the backend. For example, on a page, as well as in a widget designer. For more information, see [Use content selectors outside of a widget designer's view](Use-content-selectors-outside-of-a-widget-designer's-view).

The **sfImageSelector** is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name: **sfImageSelector**.

The following image is an example of an image selector:

![Image title](Documentation/Images/sfImageSelector.png)

##### Attributes

The **sfImageSelector** directive exposes the following attributes:

| Attribute  | Description  |
|---|---|
| **sf-model** | Accepts a scope variable that holds the selected items. |
| **sf-filter** | Accepts a filter object to use when filtering displayed items. |
| **sf-provider** | Accepts a provider name to use when retrieving the items to display. |
| **sf-multiselect**  | Specifies whether the image selector allows multiple items to be selected. If not present or set to **false**, every time you click the array of selected items will hold only one item - the clicked one.|
| **sf-deselectable**  | Specifies whether the image selector allows selected items to be deselected when they are clicked again. If an item is deselected, it is removed from the array of selected items. |
| **sf-template-url**  | Allows you to override the template of the image selector. |
| **sf-template-assembly**  | Specifies the assembly where the template of the image selector is located. |


### Add the image selector directive

The following example demonstrates how to add a image selector directive in a widget designer's view.

To enable _AngularJs_ to link the **sfImageSelector** directive in your custom designer view, you must load the script of the directive and add a dependency to the module:

1. In your **DesignerView.YourView.json** file, add a scripts array. As a result, the file content should be similar to the following:

   ```JSON
   {
	"priority": 1,
	"scripts": [
		"Mvc/Scripts/Angular/angular-resource.min.js",
		"Mvc/Scripts/expander.js",
		"Mvc/Scripts/ng-tags-input.min/ng-tags-input.min.js",
		"client-components/fields/sf-fields.js",
		"client-components/fields/flat-taxon-field/sf-flat-taxon-field.js",
		"client-components/collections/sf-infinite-scroll.js",
		"client-components/collections/sf-collection.js",
		"client-components/collections/sf-tree.js",
		"client-components/sorting/sf-sort-box.js",
		"client-components/search/sf-search-box.js",
		"client-components/selectors/common/sf-services.js",
		"client-components/selectors/common/sf-selectors.js",
		"client-components/selectors/common/sf-list-selector.js",
		"client-components/selectors/common/sf-items-tree.js",
		"client-components/selectors/common/sf-selected-items-view.js",
		"client-components/selectors/taxonomies/sf-flat-taxon-service.js",
		"client-components/selectors/taxonomies/sf-hierarchical-taxon-service.js",	
		"client-components/selectors/taxonomies/sf-taxonomy-service.js",
		"client-components/selectors/taxonomies/sf-hierarchical-taxon-selector.js",
		"client-components/selectors/media/sf-media-service.js",
		"client-components/selectors/media/sf-media-filter.js",
		"client-components/selectors/media/sf-library-selector.js",
		"client-components/fields/drag-drop/sf-drag-drop.js",
		"client-components/selectors/common/sf-provider-service.js",
		"client-components/selectors/common/sf-provider-selector.js",
		"client-components/selectors/media/sf-image-selector.js"
	    ]
    }

   ```
2. In your **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfImageSelector', 'sfSelectors');
   ```
3. In your **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfImageSelector** directive:

  ```HTML
    <sf-image-selector 
        sf-model="selectedItems"
        sf-deselectable
        sf-multiselect/>
  ```
4. In your designer's controller, add the following code:

    ```Javascript
    designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
            $scope.selectedItems = [];
    }]);
    ```
    The code above shows all images and enables you to select and deselect any of them since both the **sf-deselectable** and **sf-multiselect** attributes are present. The values of the selected images are kept in the _selectedItems_ array.

### Subscribe to image uploaded event

To provide notification when an image is uploaded the **sfImageSelector** directive emits a custom selection event. To subscribe to the selection event, use the following code in your desinger's controller:

`$scope.$on('sf-image-selector-image-uploaded', function (event, uploadedImageInfo) { }); `