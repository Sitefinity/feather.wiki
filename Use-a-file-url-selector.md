This tutorial demonstrates how to add a file url selector in a designer's view. This selector lists files that you have inside Sitefinity's web application folder and allows you to select existing file. As a result selector provides you with the selected file's url.

### Adding a file selector

1. In your **DesignerView._YourView_.json** file you have to add a **components** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "components" : ["sf-file-url-selector"]
}
    ```

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
...
scope.extension = 'css';
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-file-url-selector sf-model="selectedUrl" sf-extension="extension"></sf-file-url-selector>
    ```

The values of the attributes are scope properties that you must have added in your widgets controller.

Use the **sf-model** attribute to set or retrieve selected file url.

Use the **sf-extension** attribute to restrict allowed files depending on their extension.This attribute is required.