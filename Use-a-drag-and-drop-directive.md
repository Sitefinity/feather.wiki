_Feather_'s **sfDragDrop** is a directive that adds _Drag & Drop_ functionality to an _HTML_ element. Using this directive you can drag one or several files over a specified _HTML_ element. When a drop event occurs a delegate is called. The **sfDragDrop** directive is defined in a module with the same name: **sfDragDrop**. 

#### Arttibutes

The **sfDragDrop** directive exposes the following attributes:

| Attribute  | Description  |
|---|---|
| **sf-template-html** | Passes the markup that is included at the beginning of the directive's host element |
| **sf-data-transfer-callback** | Passes a delegate that is called when a drop occurs. The _dataTransferObject_ is resolved as an argument when calling the delegate. For more information, see ([DataTransfer API](https://msdn.microsoft.com/en-us/library/ie/ms535861(v=vs.85).aspx)); |

#### CSS classes

The **sfDragDrop** directive adds the following _CSS_ classes to the _HTML_ host element:

| CSS class | Action |
|---|---|
| **sf-Drag-start** | Added when dragging is in progress |
| **sf-Drag-over** | Added when dragging is in progress over the element |

### Add the drag and drop directive

The following example demonstrates how to add a drag and drop directive in a widget designer's view.

To enable _AngularJs_ to link the **sfDragDrop** directive in your custom designer view, you must load the script of the directive and add a dependency to the module:

1. In your **DesignerView.YourView.json** file, add a scripts array. As a result, the file content should be similar to the following:
    
    ```json
 {
        "priority": 1,
        "scripts": [
			"client-components/selectors/common/sf-selectors.js",
            "client-components/fields/drag-drop/sf-drag-drop.js"
            ]
}
    ```

2. In your **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

    ```JavaScript
    var designerModule = angular.module('designer');
    designerModule.requires.push('sfDragDrop');
    ```
3. In your **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfDragDrop** directive:

    ```HTML
  <div sf-drag-drop sf-data-transfer-callback="dataTransferDropped(dataTransferObject)"></div>
    ```

4. In your designer's controller, add the following code:
    ```JavaScript
      designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
        $scope.dataTransferDropped = function (dataTransferObject) {
            if (dataTransferObject.files && dataTransferObject.files[0]) {
                alert(dataTransferObject.files[0].name);
            }
        };
    }]);
    ```
    The code above is called when a drop event occurs. As a result, an alert displays the name of the first file that was dropped in the _HTML_ element hosting the **sfDragDrop** directive.