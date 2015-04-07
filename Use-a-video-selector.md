The video selector enables you to display and retrieve one or several selected videos. 

Using the document selector, you can:
* Select and deselect videos
* Select one or multiple videos
* Upload videos by either selecting them from a list, or using drag and drop
* Search for videos in the currently opened library or in all libraries
* Select the provider from which to retrieve videos
* Filter documents by _Libraries_, _Categories_, _Tags_, or _Dates_
* Sort documents by _Title_, _Date created_, or _Date modified_

**NOTE**: You can change the video selector's behavior by editing the _Advanced_ settings. 

The videos you select are kept in a scope **array** variable. The default template visualizes videos using the **sfCollection** directive. For more information, see [Use a generic collection directive] (Use-a-generic-collection-directive). 

You can use the video selector in the frontend, as well as in the backend. For example, on a page, as well as in a widget designer. For more information, see [Use content selectors outside of a widget designer's view](Use-content-selectors-outside-of-a-widget-designer's-view).

The **sfVideoSelector** is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name: **sfVideoSelector**.

The following image is an example of an document selector:

![Image title](Documentation/Videos/videoSelector.PNG)

##### Attributes

The **sfVideoSelector** directive exposes the following attributes:

| Attribute  | Description  |
|---|---|
| **sf-model** | Accepts a scope variable that holds the selected items. |
| **sf-filter** | Accepts a filter object to use when filtering displayed items. |
| **sf-provider** | Accepts a provider name to use when retrieving the items to display. |
| **sf-multiselect**  | Specifies whether the video selector allows multiple items to be selected. If not present or set to **false**, every time you click the array of selected items will hold only one item - the clicked one.|
| **sf-deselectable**  | Specifies whether the video selector allows selected items to be deselected when they are clicked again. If an item is deselected, it is removed from the array of selected items. |
| **sf-template-url**  | Allows you to override the template of the video selector. |
| **sf-template-assembly**  | Specifies the assembly where the template of the video selector is located. |

### Add the video selector directive

The following example demonstrates how to add a video selector directive in a widget designer's view.

To enable _AngularJs_ to link the **sfVideoSelector** directive in your custom designer view, you must load the script of the directive and add a dependency to the module:

1. In your **DesignerView.YourView.json** file, add a scripts array. As a result, the file content should be similar to the following:

   ```JSON
   {
	"priority": 1,
	"components" : ["sf-video-selector"]
    }

   ```
2. In your **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfVideoSelector', 'sfSelectors');
   ```
3. In your **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfVideoSelector** directive:

  ```HTML
    <sf-video-selector 
        sf-model="selectedItems"
        sf-deselectable
        sf-multiselect>
    </sf-video-selector>
  ```
4. In your designer's controller, add the following code:

    ```Javascript
    designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
            $scope.selectedItems = [];
    }]);
    ```
    The code above shows all video and enables you to select and deselect any of them since both the **sf-deselectable** and **sf-multiselect** attributes are present. The values of the selected video are kept in the _selectedItems_ array.

### Subscribe to video uploaded event

To provide notification when a video is uploaded the **sfVideoSelector** directive emits a custom selection event. To subscribe to the selection event, use the following code in your desinger's controller:

`$scope.$on('sf-video-selector-video-uploaded', function (event, uploadedVideoInfo) { }); `