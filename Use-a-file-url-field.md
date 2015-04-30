_Feather_'s **sfFileUrlField** is a directive that allows you to choose a file with a certain extension from your SitefinityWebApp folder and returns you it's url. Passing an extension is obligatory and all the files shown will e of this type. The allowed extensions are 'css','js' and 'html'. The **sfFileUrlField** directive is defined in a module with the same name: **sfFileUrlField**. 

#### Arttibutes

The **sfFileUrlField** directive exposes the following attributes:

| Attribute  | Description  |
|---|---|
| **sf-model** | Accepts a scope variable that holds the selected url of the file. |
| **sf-extension** | Accepts a string as the file extension to search for. |
| **sf-title** | Accepts a string as the title to show on the modal window when selecting file. |
| **sf-template-url**  | Allows you to override the template of the sfFileUrlField directive. |
| **sf-template-assembly**  | Specifies the assembly where the template of the sfFileUrlField directive is located. |

### Add the sfFileUrlField directive

The following example demonstrates how to add a sfFileUrlField directive in a widget designer's view.

To enable _AngularJs_ to link the **sfFileUrlField** directive in your custom designer view, you must load the script of the directive and add a dependency to the module:

1. In your **DesignerView.YourView.json** file, add a scripts array. As a result, the file content should be similar to the following:
    
    ```json
 {
        "priority": 1,
        "components" : ["sf-file-url-field"]
}
    ```

2. In your **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

    ```JavaScript
    var designerModule = angular.module('designer');
    designerModule.requires.push('sfFileUrlField');
    ```
3. In your **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfFileUrlField** directive:

    ```HTML
  <sf-file-url-field sf-model="fileUrl" sf-extension="css" sf-title="Select CSS file"></sf-file-url-field>
    ```

4. In your designer's controller, add the following code:
    ```JavaScript
      designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
        $scope.fileUrl = null;
    }]);
    ```
    The code above is storing a selected css file url in the $scope.fileUrl variable.