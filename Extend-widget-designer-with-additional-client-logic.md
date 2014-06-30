This topic will explain how to extend widget designers with additional client logic. Follow the steps below:


1. In Visual Studio, open you Sitefinity project.
2. Navigate to _ResourcePackages>>Bootstrap>>MVC>>Views>>ContentBlock_ folder.
3. Expand the _ContentBlock_ node and open the _Designer.ClientReferences.cshtml_ file.

The following code is the default content of the file: 


    @using Telerik.Sitefinity.Frontend.Mvc.Helpers
    
    <input type="hidden" id="defaultView" value='PropertyGrid' />
    
    @* Latest compiled and minified CSS *@
    <link rel="stylesheet" href='@Url.WidgetContent("Mvc/Scripts/Bootstrap/css/bootstrap.min.css")'>
    @* Optional theme *@
    <link rel="stylesheet" href='@Url.WidgetContent("Mvc/Styles/sitefinity-theme.min.css")'>
    
    <script src='@Url.WidgetContent("Mvc/Scripts/Designer/modal-dialog.js")'></script>
    <script src='@Url.WidgetContent("Mvc/Scripts/Designer/designer.js")'></script>
    <script src='@Url.WidgetContent("Mvc/Scripts/Designer/property-grid.js")'></script>
    <script src='@Url.WidgetContent("Mvc/Scripts/breadcrumb.js")'></script>

You can change the value of the hidden input with ID _defaultView_ to be one of your custom views. For more information, see [Create a custom designer view](https://github.com/Sitefinity/feather/wiki/Create-a-custom-designer-view). 

In case you want to extend the Simple view, enter Simple as a value in the input field:

    <input type="hidden" id="additionalDependencies" value='["myCustomModule"]' />
    
You can also plug additional dependencies on the designer by adding the following input at the top of the file:

    <input type="hidden" id="additionalDependencies" value='["myCustomModule"]' />

Such additional dependencies may be [Kendo UI](http://blogs.telerik.com/kendoui/posts/13-06-24/announcing-angular-kendo-ui) dependencies. For example:

    <input type="hidden" id="additionalDependencies" value='["kendo.directives", "sharedContentServices"]' />

__NOTE__: Make sure that the elements in the array in the value are wrapped in double quotes so the value is a valid JSON.

## Create your own AngularJs controller for the designer

When you have created a new designer view Feather automatically creates for you AngularJs controller for this view. Still you can add your own AngularJs controller for it in case you need to perform more complicated logic and add its script at the bottom of the _Designer.ClientReferences_ template. Your controller is expected to be named as the corresponding view with a "Ctrl" suffix and that controller is expected to be a part of the designer module. This way Feather will automatically associate the new controller with the view that you have created. Here is a sample controller:

       designerModule.controller('DefaultCtrl', ['$scope', 'propertyService', 'dialogFeedbackService', function ($scope, propertyService, dialogFeedbackService) {
        $scope.Feedback = dialogFeedbackService;
        $scope.Feedback.ShowLoadingIndicator = true;

        propertyService.get()
            .then(function (data) {
                if (data) {
                    $scope.Properties = propertyService.toAssociativeArray(data.Items);
                }
            }, 
            function (data) {
                $scope.Feedback.ShowError = true;
                if (data)
                    $scope.Feedback.ErrorMessage = data.Detail;
            })
            .finally(function () {
                $scope.Feedback.ShowLoadingIndicator = false;
            });
    }]);


 This controller shows how the widget properties could be populated by invoking the property service.