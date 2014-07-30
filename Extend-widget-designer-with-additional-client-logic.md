This topic will explain how to extend widget designers with additional client logic.

Each view of the designer can require a set of additional scripts to be rendered. This set is defined in a file which contains JSON. This file should have the same name as the file containing the view template but with `.json` extension.

For example if you want to add additional script reference to the ContentBlock widget designer's simple view you should create a `DesignerView.Simple.json` with the following content:

```
{
  "priority": 1,
  "scripts": [
    "Mvc/Scripts/ContentBlock/shared-content-services.js",
    "Mvc/Scripts/MyAdditionalScript.js"
  ]
}
```

`shared-content-services.js` is used by the default Simple view of the ContentBlock designer so you should add it as you override the JSON. `priority` indicates that the respective view should be displayed by default rather than the views that has lower priority. If you create a new view and you want it to be the default one then just set a higher priority to it.

## Create your own AngularJs controller for the designer

When you have created a new designer view Feather automatically creates for you AngularJs controller for this view. Still you can add your own AngularJs controller for it in case you need to perform more complicated logic. 

The script for your view will be referenced by convention if it is in `Mvc\Scripts\[WidgetName]\designerview-[viewname].js`. That is either the Mvc folder in your Sitefinity web application or a folder inside the assembly where the widget controller is implemented. When the file is in an assembly you should make sure to add it inside the project files and set its build action to "Embedded resource".

Your controller is expected to be named as the corresponding view with a "Ctrl" suffix. You can either define it directly in the `designer` module (`angular.module('designer').controller(...);`) or define it in its own module and then add that module to the `designer` module's dependencies (`angular.module('designer').requires.push('myCustomModule');`). This way Feather will automatically associate the new controller with the view that you have created.

This is a sample controller for a view named `Custom`:

    var customModule= angular.module('customModule', ['pageEditorServices', 'breadcrumb']);
    angular.module('designer').requires.push('customModule');

    //basic controller for the advanced designer view
    customModule.controller('CustomCtrl', ['$scope', 'propertyService',
        function ($scope, propertyService) {
            $scope.feedback.showLoadingIndicator = true;

            propertyService.get()
                .then(function (data) {
                    if (data) {
                        $scope.properties = propertyService.toAssociativeArray(data.Items);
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
            }]);


This controller shows how the widget properties could be populated by invoking the property service.
`feedback` comes from the `$rootScope` and enables controllers to manipulate some of the dialog's interface.
