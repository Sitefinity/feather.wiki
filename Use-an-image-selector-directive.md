_Feather_'s **sfImageSelector** directive enables you to display and retrieve the selected image (or images). The default template visualizes images using the [sfCollection directive] (https://github.com/Sitefinity/feather-docs/wiki/Use-a-generic-collection-directive), allows you to upload (both by selecting or drag and dropping) images, enables you to select provider from which to retrieve the shown images, enables you to filter them by different properties (library, category, tag, date created), to sort them by title, date created or date modified, to search for images (both in all libraries and the current opened one - depending on your advanced settings) and to select (and deselect if enabled) one (or multiple if enabled) images, holding them in a scope **array** variable. 

You can use the directive in the frontend, as well as in the backend. For example, on a page, as well as in a widget designer. For more information, see [Use content selectors outside of a widget designer's view](Use-content-selectors-outside-of-a-widget-designer's-view).

The **sfImageSelector** is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name: **sfImageSelector**.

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
   angular.module('designer').requires.push('sfImageSelector');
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
    The code above shows all images and enables you to select (and deselect) many of them - both the **sf-deselectable** and **sf-multiselect** are present. The selected images will be in the selectedItems array.

### Subscribe to image uploaded event

To provide notification when an image is uploaded the **sfImageSelector** directive emits a custom selection event. To subscribe to the selection event, use the following code in your desinger's controller:

`$scope.$on('sf-image-selector-image-uploaded', function (event, uploadedImageInfo) { }); `