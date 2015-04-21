Similar to Sitefinity, all Feather widgets have designers where you configure widget properties. By default Feather widgets have two designer modes – simple and advanced. Simple mode is the user friendly way to configure a widget. In the advanced mode you configure individual properties of the widget. In addition you can add additional custom views to the widget designer by adding new template files. The following tutorial gives a step-by-step explanation how to create new custom designer view.
 
### Create the template file

To create a custom view for your widget designer, you need to create a new template file. The file name of this template should follow the convention below:

    ~/Mvc/Views/[WidgetName]/DesignerView.[ViewName].[extension]

The extension of the template file depends on your view engine – for Razor the valid extension is _cshtml_, for WebForms the extension is _aspx_, and so on. See [this article](http://www.codeproject.com/Articles/467850/ASP-NET-MVC-view-engines) for basic overview of different view engines.

The following image illustrates the folder structure of a custom designer view for a _ContentBlock_ widget:

![Designer folder structure](Documentation/Images/DesignerFolderStructure.jpg)

### Template file content

The widget designer is an [AngularJs](https://angularjs.org/) module where each view has a controller. By default, all properties of the server controller are bound to _$scope.properties_ on the AngularJs controller. For more information, see [What are Scopes?](https://docs.angularjs.org/guide/scope) 

Using _$scope.properties_ enables you to bind properties of the widget directly in your designer view template without writing any additional code.

The following code line demonstrates how you can accomplish a binding to a property Content of the _ContentBlock_ widget:

    <input ng-model="properties.Content.PropertyValue" type="text" />

Also you could extend the designer with additional client logic. For more information, see [this article](https://github.com/Sitefinity/feather/wiki/Extend-widget-designer-with-additional-client-logic).

### Result:

When you open your project in a browser, you can drag and drop the _ContentBlock_ widget on any page. In the widget designer, you can see the button for _MyView_ custom view:

![MyView button](Documentation/Images/MyViewButton.jpg)

When you click on the _MyView_ button, you see your custom widget designer view:

![Designer's new view](Documentation/Images/MyViewDesigner.jpg)

### Making your designer view the default one

By default, the new designer view you created is not the default you see when you open the designer. To change that, you need to create a  ~/Mvc/Views/[WidgetName]/DesignerView.[ViewName].json file. It is used both for specifying the priority of your designer view and the component/script dependencies it has. You can find out more about specifying your component/script dependencies [here](https://github.com/Sitefinity/feather/wiki/Extend-widget-designer-with-additional-client-logic). In order to make your designer view the default one, you have to set it's priority to 1 (the highest). Your file should look like this:
```
{
  "priority": 1
}
```