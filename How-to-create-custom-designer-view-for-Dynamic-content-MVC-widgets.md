All Sitefinity widgets have designers where you configure widget properties. Feather widgets have designers as well. In this tutorial you will learn how to create custom designer views for Dynamic content MVC widgets. For more information on creating custom designer view for content controls, see [Create a custom designer view](https://github.com/Sitefinity/feather/wiki/Create-a-custom-designer-view). 

###Create the template file

To create a custom view for your widget designer, you need to create a new template file. The filename of this template should follow this convention:

 ```
~/Mvc/Views/[DynamicContentTypeName]/DesignerView.[ViewName].[extension]
 ```

In DynamicContentTypeName you must put the name of your dynamic content type.

**NOTE**: If you have created a dynamic type with name *Countries*, the folder name must be named with singular form (*Country* instead of *Countries*).

ViewName is the name of your custom designer view. For example: **MyView**.

The extension of the template file depends on your view engine – for Razor the valid extension is cshtml, for WebForms the extension is aspx, and so on.

The following image illustrates the folder structure of a custom designer view for a Dynamic content type with name **Country**:

![Custom Designer View](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/customDynamicDesignerView2.JPG)
