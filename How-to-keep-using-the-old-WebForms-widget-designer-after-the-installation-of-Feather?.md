The Feather project introduces a new lighter MVC designer for Sitefinity widgets. The new designer is open to any MVC widget. Alongside this we have provided a feature that can allow you replace the new designer with the old one. In fact, you now have the ability to replace the existing widget designer with whatever custom window suits your needs best. 
In order to keep using the old WebForms designer just place this attribute on the top of your controller classes
```CSharp
using Telerik.Sitefinity.Frontend.Designers;
[DesignerUrl("")]
```

In case you want to open your custom designer instead of the built in ones, you can add as an argument your custom URL. 
This attribute could be used over the old WebForms controls as well. This will make them use the new designer. Just set the following URL in the DesignerUrl attribute:
```CSharp
/Telerik.Sitefinity.Frontend/Designer/GetDesigner/[MyWidgetName] 
```