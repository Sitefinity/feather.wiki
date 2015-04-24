The aspect ratio selection enables you to display and retrieve selected width, height and aspect ratio. 

The settings you select are kept in an object variable that has "width", "height" and "aspectRatio" properties. The default template visualizes 4 options for aspect ratio - "Auto", "4x3", "16x9", "Custom". When "Auto" is selected, you can not edit "width" and "height". When "4x3" or "16x9" aspect ratio option is selected, when you edit the "width" or "height", the other field ("height" or "width" respectively) will also change to fit in the selected aspect ratio.

You can use the aspect ratio selection in the frontend, as well as in the backend. For example, on a page, as well as in a widget designer. For more information, see [Use content selectors outside of a widget designer's view](Use-content-selectors-outside-of-a-widget-designer's-view).

The **sfAspectRatioSelection** is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name: **sfAspectRatioSelection**.

##### Attributes

The **sfAspectRatioSelection** directive exposes the following attributes:

| Attribute  | Description  |
|---|---|
| **sf-model** | Accepts a scope variable that holds the selected width, height and aspect ratio. |
| **sf-template-url**  | Allows you to override the template of the aspect ratio selection. |
| **sf-template-assembly**  | Specifies the assembly where the template of the aspect ratio selection is located. |

### Add the aspect ratio selection directive

The following example demonstrates how to add a aspect ratio selection directive in a widget designer's view.

To enable _AngularJs_ to link the **sfAspectRatioSelection** directive in your custom designer view, you must load the script of the directive and add a dependency to the module:

1. In your **DesignerView.YourView.json** file, add a scripts array. As a result, the file content should be similar to the following:

   ```JSON
   {
	"priority": 1,
	"components" : ["sf-aspect-ratio-selection"]
    }

   ```
2. In your **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfAspectRatioSelection', 'sfServices');
   ```
3. In your **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfAspectRatioSelection** directive:

  ```HTML
    <sf-aspect-ratio-selection sf-model="aspectRatioModel"></div>
  ```
4. In your designer's controller, add the following code:

    ```Javascript
    designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
            $scope.aspectRatioModel = {
                width : 200,
                height : 150,
                aspectRatio : 'Auto'
            };
    }]);
    ```
    The code above shows an aspect ratio selection that enables you to select and edit aspect ratio, width and height. The selected values are kept in the aspectRatioModel object.