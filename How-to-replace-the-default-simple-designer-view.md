The default MVC widget designer is highly customizable and provide multiple extensibility points for replacing and modifying its components. The whole designer could be replaced for the specific widget, the modal dialog which opens it could be replaced, and even the advanced and simple edit view could be modified separately.

Currently when try to edit the MVC widget a bootstrap modal dialog is opened. In this bootstrap dialog by default we display Master.Designer.cshtml template. It provides basic functionality needed for the designer - Save, Close buttons, property list and references to the controlPropertiesServices angular module which handles extracting and persisting of the widget properties.

Inside the Master.Designer we load simple and advanced views which provide interface for editing of the widget properties. Both of these views can be easily customized by following these steps:

Let’s say you want to replace the default simple view.

* Add new file named Master.Designer.cshtml inside the following widget folder:
[Widget assembly]/Mvc/Views/[widget name]/

And set it to embedded resource. Copy in the content of the file ContentBlock/Mvc/Views/ContentBlock/Master.Designer.cshtml

* Add new file named Simple.Designer.cshtml inside the following widget folder:
/Mvc/Views/[widget name]/

And set it to embedded resource. This view will be automatically resolved by the Master.Designer. For replacing the default Advanced view this file should be named “Advanced.Designer.cshtml”.

* If needed you can register your own angular module to handle the client side functionality in the new simple designer template. This module can be registered in the Master.Designer.cshtml file:

* Add the new module as dependency for the “designer” module

```javascript
var requiredModules = ['masterDesigner', 'advancedDesignerModule', 'newSimpleDesignerModule', 'controlPropertyServices', 'ngRoute'];
var designerModule = angular.module('designer', requiredModules);
```

* Change the controller that will be invoked on a route change with the new controller:
```javascript
        designerModule.config(function ($routeProvider) {
            $routeProvider
                //the route points to a MVC controller action that returns a proper view
                .when('/advanced', {
                    templateUrl: 'advanced-designer-view', controller: 'AdvancedDesignerModuleCtrl'
                })
                .when('/simple', {
                    templateUrl: 'simple-designer-view', controller: 'NewSimpleDesignerModuleCtrl'
                })
                .when('/', {
                    templateUrl: 'simple-designer-view', controller: 'NewSimpleDesignerModuleCtrl'
                });
        });
```
* Create your own module 'newsimpleDesignerModule'. Please have in mind that it you can use the default PropertyDataService that we provide in order to automatically reuse the save of the properties when user edit them and click Save. For this purpose the new module could look like this:
```javascript
        var newSimpleDesignerModule = angular.module('newSimpleDesignerModule', ['controlPropertyServices']); 

        newSimpleDesignerModule.controller('NewSimpleDesignerModuleCtrl', ['$scope', 'PropertyDataService',
            function ($scope, PropertyDataService) {
 
                var onGetPropertiesSuccess = function (data) {
                    $scope.Items = data.Items;
                };
 
                var onGetError = function (data, status, headers, config) {
                    //custom logic
                }
 
                PropertyDataService.getProperties(onGetPropertiesSuccess, onGetError);           
         }]);
```