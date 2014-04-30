With Feather project we have introduced new lighter MVC designer for the Sitefinity widgets. Now we open this new designer for all MVC widgets. Along with this we have provided a functionality that can allow you replace this new designer with the old one. In fact, now you have the ability to replace the existing widget designer with whatever custom window suits your needs best. 
In order to keep using the old WebForms designer just place this attribute on the top of your controller classes
```CSharp
using Telerik.Sitefinity.Frontend.Designers;
[DesignerUrl("")]
```

In case you want to open your custom designer instead of the build in ones, you can add as argument your custom URL. 
This attribute could be used over the old WebForms controls as well. This will make them use the new designer. Just set the following URL in the DesignerUrl attribute:
```CSharp
/Telerik.Sitefinity.Frontend/Designer/GetDesigner/[MyWidgetName] 
```