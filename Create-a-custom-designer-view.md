All Sitefinity widgets, widgets have designers where you configure widget properties. Feather widgets have designers as well. Feather widgets have two designer modes by default – simple and advanced. Simple mode is the user friendly way to configure a widget. In the advanced mode you configure individual properties of the widget. In advance you can add additional custom views to the widget designer by adding new template files. 
 
### Create the template file

To create a custom view for your widget designer, you need to create a new template file. The filename of this template should follow this convention:

    ~/Mvc/Views/[WidgetName]/DesignerView.[ViewName].[extension]

The extension of the template file depends on your view engine – for Razor the valid extension is _cshtml_, for WebForms the extension is _aspx_, and so on. 

The following image illustrates the folder structure of a custom designer view for a _ContentBlock_ widget:

![Designer folder structure](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/DesignerFolderStructure.jpg)

### Template file content

The widget designer is an [AngularJs](https://angularjs.org/) module and each view has a controller. By default, all properties of the server controller are bound to _$scope.Properties_ on the AngularJs controller. For more information, see [What are Scopes?](https://docs.angularjs.org/guide/scope) 

Using _$scope.Properties_ enables you to bind properties of the widget directly in your designer view template without writing any additional code.

The following code line demonstrates how you can accomplish a binding to a property Content of the _ContentBlock_ widget:

    <input ng-model="Properties.Content.PropertyValue" type="text" />

Also you could extend the designer with additional client logic. For more information, see [this article](https://github.com/Sitefinity/feather/wiki/Extend-widget-designer-with-additional-client-logic).

### Result:

When you open your project in a browser, you can drag and drop the _ContentBlock_ widget on any page. In the widget designer, you can see the button for _MyView_ custom view:

![MyView button](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/MyViewButton.jpg)

When you click on the _MyView_ button, you see your custom widget designer view:

![Designer's new view](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/MyViewDesigner.jpg)