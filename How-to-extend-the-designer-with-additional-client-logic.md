If you need additional client logic you can override all client references by creating a file named "Designer.ClientReferences.cshtml". This is the default content of this file:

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

Here you can change the value of the hidden input with id "defaultView" to be one of your custom views.

You can also plug additional dependencies on the designer by adding this input at the top:

    <input type="hidden" id="additionalDependencies" value='["myCustomModule"]' />
    
Make sure that the elements in the array in the value are wrapped in double quotes so the value is a valid JSON.

If you have created a new [designer view](https://github.com/Sitefinity/feather/wiki/How-to-create-a-designer-view). You can write your own AngularJs controller for it and add its script at the bottom of the Designer.ClientReferences template. Your controller is expected to be named as the corresponding view with a "Ctrl" suffix and that controller is expected to be a part of the designer module. Here is a sample controller:

    var designerModule = angular.module('designer');

    designerModule.controller('MyViewCtrl', ['$scope', 'propertyService',
        function ($scope, propertyService) {
            $scope.ShowLoadingIndicator = true;

            propertyService.get().then(function (data) {
                if (data) {
                    $scope.Properties = propertyService.toAssociativeArray(data.Items);
                }
                $scope.ShowLoadingIndicator = false;
            }, 
            function (data) {
                $scope.ShowError = true;
                if (data)
                    $scope.ErrorMessage = data.Detail;
                $scope.ShowLoadingIndicator = false;
            });
        }
    ]);
