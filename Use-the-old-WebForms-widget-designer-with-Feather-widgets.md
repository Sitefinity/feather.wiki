With Feather, you can benefit from a new lighter MVC designer for Sitefinity widgets. You can use the new designer with any MVC widget. You can, however, replace the new MVC designer with the old WebForms widget designer. Actually, you can replace the widget designer you are currently using with any custom window that suits your needs. 

To use the WebForms widget designer, place the following attribute at the beginning of your controller classes:

```CSharp
using Telerik.Sitefinity.Frontend.Designers;
[DesignerUrl("")]
```

In case you want to use your custom designer instead of the built-in ones, you can add as argument your custom URL to the DesignerUrl attribute. You can also use this attribute along with the WebForms widgets. Thus, widgets will use the custom designer Url specified in the attribute. To do so, set the following URL in the DesignerUrl attribute:

```CSharp
/Telerik.Sitefinity.Frontend/Designer/GetDesigner/[MyWidgetName] 
```