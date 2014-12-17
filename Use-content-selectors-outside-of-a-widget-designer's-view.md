In some cases you may want to use content selectors separate from widgets like when you implement your own custom controls or views.
The following tutorial demonstrates steps to use a content selector outside of a widget designer's view. The example will show a controller with a view that contains a fully functional Angular single page application with a selector for dynamic items. For more information, see [AngularJS](https://docs.angularjs.org/).

 The controller is registered with a route so it can be used in a Classic MVC mode. It also can be used as a MVC widget in Pure or Hybrid mode. See the [Three MVC modes](http://www.sitefinity.com/documentation/documentationarticles/developers-guide/sitefinity-essentials/how-does-sitefinity-use-asp.net-mvc/three-mvc-modes) article from the Sitefinity documentation for the differences between the Classic, Pure and Hybrid MVC modes.

###Prerequisites
Before you begin, please read the documentation article about [Sitefinity's Classic MVC mode](http://www.sitefinity.com/documentation/documentationarticles/developers-guide/sitefinity-essentials/how-does-sitefinity-use-asp.net-mvc/three-mvc-modes/classic-mode). For an overview on how the content selectors are working, see [Use a single content item selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

##Create a MVC controller

1. Create a controller that will have only one action that returns a view.:

    ```C#
    using System;
    using System.Linq;
    using System.Web.Mvc;
    using Telerik.Sitefinity.Mvc;
    
    namespace SitefinityWebApp.Mvc.Controllers
    {
        public class AppController : Controller
        {
            public ActionResult Index()
            {
                return View();
            }
        }
    }
    ```
    
As any MVC controller, you must inherit the Controller class and add an Index action that will return the default view.

2. Register a route to invoke the controller:

To add a route that will invoke our controller when an URL is requested, put the following sample code in your **Global.asax** file in the Application_Start method:

    ```C#
    protected void Application_Start(object sender, EventArgs e)
    {
        Bootstrapper.MVC.MapRoute(
            "Classic",
            "app",
            new { controller = "App", action = "Index"}
        );
    }
    ```
    
##Create a view

In the view you must reference all needed scripts and will bootstrap your AngularJS application. Inside it we will place the content selector's directive.

1. Register the scripts and style-sheets as shown in the code below:

    ```html
    <link rel="stylesheet" href="/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Scripts/Bootstrap/css/bootstrap.min.css">
    <link rel="stylesheet" href='/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Styles/sitefinity-theme.min.css'>
    <link rel="stylesheet" href='/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Styles/sitefinity-backend.min.css'>
    <link href="http://cdn.kendostatic.com/2014.2.716/styles/kendo.common.min.css" rel="stylesheet" />
    <link href="http://cdn.kendostatic.com/2014.2.716/styles/kendo.default.min.css" rel="stylesheet" />
    
    <script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Scripts/Angular/angular.min.js"></script>
    <script src="~/Mvc/Scripts/kendo.web.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Scripts/Kendo/angular-kendo.js"></script>
    <script src="/Telerik.Sitefinity.Frontend/ServerContext.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Scripts/Angular/angular-resource.min.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Scripts/Angular/angular-route.min.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Scripts/Bootstrap/js/ui-bootstrap-tpls-0.11.0.min.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/Mvc/Scripts/Designer/modal-dialog.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/client-components/selectors/common/sf-services.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/client-components/selectors/dynamic-modules/sf-data-service.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/client-components/selectors/common/sf-selectors.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/client-components/selectors/common/sf-list-selector.js"></script>
    <script src="/Frontend-Assembly/Telerik.Sitefinity.Frontend/client-components/selectors/dynamic-modules/sf-dynamic-items-selector.js"></script>
    ```
    
2. Register the JavaScript file containing the Angular controller of the application. 

    ```html
    <script src="~/Mvc/Scripts/App/app.js"></script>
    ```
    
**NOTE:** You must have a folder with the name of your MVC controller inside **Mvc/Scripts**. In the sample above the folder is with name **App**.

3. Add the markup of the application:

In the markup you must declare that Angular should bootstrap a new app with the module **app**. Inside it you have a controller with name **MainCtrl**.

    ```html
    <div ng-app="app">
        <div ng-controller="MainCtrl">
            <span>Dynamic items selector</span>
            <sf-list-selector sf-dynamic-items-selector sf-item-type="dynamicType"></sf-list-selector><br />
        </div>
    </div>
    ```
    
Also the dynamic item selector is added with item type dynamicType. See [Use a dynamic item selector](https://github.com/Sitefinity/feather/wiki/Use-a-dynamic-items-selector) for more information.

##Create Angular application:

Now you must declare a new module with its dependencies. It should have a controller with a property in the scope that will contain the full name of the dynamic type which items that you want to show.

```javascript
angular.module("app", ["sfSelectors", "modalDialog"])
    .controller("MainCtrl", ["$scope", function ($scope) {
        $scope.dynamicType = "Telerik.Sitefinity.DynamicTypes.Model.SomeModule.SomeType";
    }]);
```
    
In the sample above, **Telerik.Sitefinity.DynamicTypes.Model.SomeModule.SomeType** is the dynamic type. You can get your type name from the code reference provided on the module builder's administration page. See [Working with the module programmatically](http://www.sitefinity.com/documentation/documentationarticles/using-your-custom-module).

##Configure the Sitefinity context:

If your Sitefinity website has more than one language and you want to select items that are published in a culture different than the default one, you have to configure the **services** module as shown below:

```javascript
var context = {
    uiCulture: 'en'
};

angular.module("test", ["sfSelectors", "modalDialog"])
.controller("MainCtrl", ["$scope", function ($scope) {
    $scope.dynamicType = "Telerik.Sitefinity.DynamicTypes.Model.TestModule.SomeType";
    $scope.context = context;
}]);

//Set a server context that will be used by the serverContextProvider.
angular.module('sfServices').config(['serverContextProvider', function (serverContextProvider) {        
    serverContextProvider.setServerContext(context);
}])
```

The **context** object should have a property **uiCulture** containing the short name of the desired culture. You can bind this object to an HTML input element. For example:

```html
<select ng-model="context.uiCulture">
    <option value="de">Hy</option>
    <option value="en">En</option>
</select>
```
This way you can change the value of the UI Culture without refreshing the page.
    
With this you are now ready to use the dynamic items selector outside of a widget designer's view. You can use the sample for any of the other available content selectors in a similar way.