This article explains how to enable Feather functionality in MVC widgets created using the Sitefinity Thunder Visual Studio extension.

Once you setup Sitefinity Thunder, it installs a template named _Sitefinity MVC Widget with Designer_ in the _Add new item_ dialog in your Visual Studio project. This template creates a simple Hello World widget with a default model, view and controller. It also creates a default Web Forms based widget designer and registers the widget in the toolbox.

Here are the steps you need to follow if you want to switch to the new Angular-based widget designers introduced with Feather:

1.Add the ControllerContainer attribute to `AssemblyInfo.cs` of your project
``` C#
using Telerik.Sitefinity.Frontend.Mvc.Infrastructure.Controllers.Attributes;
[assembly: ControllerContainer] 
```

2.Remove associations to the old designer from your widget  
If you selected the option _Create a designer_ when generating your widget, Sitefinity Thunder automatically added the `ControlDesigner` attribute to your controller class. Simply delete it, so Feather will load the new Angular-based designers.

3.Build your project. Now you can [create a custom designer view](Create-a-custom-designer-view).