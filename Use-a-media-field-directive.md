_Feather_'s **sfMediaField** directive enables you to select and display a document or a video from the existing libraries in your website. In addition you can also use this directive to upload a document or a video to a library.

After you select a document or a video, the default template lists information about its base properties such as _type_, _size_ and _upload date_. To change the selected item press the _Change document/Change video_ button which fires a document or a video selector. For more information see, [Use a document selector](Use-a-document-selector) and [Use a video selector](Use-a-video-selector). To edit the selected item press the _Edit all properties_ button, which opens the _Edit document/Edit video_ dialog.

You can use the directive in the frontend, as well as in the backend. For example, on a page, as well as in a widget designer. For more information, see [Use content selectors outside of a widget designer's view](Use-content-selectors-outside-of-a-widget-designer's-view).

The **sfMediaField** is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name: **sfMediaField**.

The following image is an example of a document field:

![Document field](Documentation/Images/MediaField.png)

##### Attributes

The **sfMediaField** directive exposes the following attributes:

| Attribute  | Description  |
|---|---|
| **sf-model** | Accepts a scope variable that holds the id of the selected item. |
| **sf-media** | Accepts a scope variable that holds the selected item. |
| **sf-media-type** | Specifies the media type. The value can be _documents_ or _videos_. |
| **sf-provider** | Accepts a provider name to use when retrieving the items to display. |
| **sf-template-url**  | Allows you to override the template of the document/video field. |
| **sf-template-assembly**  | Specifies the assembly where the template of the document/video field is located. |
| **sf-auto-open-selector**  | Specifies if the document/video selector will open initially if no item is bound. |


### Add the document or the video field directive

The following example demonstrates how to add a document or a video field directive in a widget designer's view.

To enable _AngularJs_ to link the **sfMediaField** directive in your custom designer view, you must load the script of the directive and add a dependency to the module:

1. In your **DesignerView.YourView.json** file, add a components array. If you want to use a document field, add _"sf-document-field"_ to the components array. If you want to use a video field, add _"sf-video-field"_. As a result, the file content for a document field should be similar to the following:

    ```JSON
{
	"priority": 1,
    "components": ["sf-document-field"]
    }
   ```
2. In your **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfFields');
   angular.module('designer').requires.push('sfSelectors');
   ```
3. In your **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfMediaField** directive:

  ```HTML
    <sf-media-field 
        sf-auto-open-selector
        sf-media-type="documents"
        sf-model="selectedMediaId"
        sf-media="selectedMedia"
        sf-provider="mediaProvider"/>
  ```
4. In your designer's controller, add the following code:

    ```Javascript
    designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
        $scope.selectedMediaId = null;
        $scope.selectedMedia = null;
        $scope.mediaProvider = null;
    }]);
    ```
   Since there is no selected item when first initialized and the **sf-auto-open-selector** attribute is present, the code above opens a document or a video selector depending on **sf-media-type** value: _documents_ or _videos_. After you perform a selection the item and its _Id_ are kept in their respective scope variables: **selectedMedia** and **selectedMediaId**. The **mediaProvider** variable holds the name of the provider from which to load the document libraries.  
   **NOTE**: The document and the video selector can load documents or videos from different providers.