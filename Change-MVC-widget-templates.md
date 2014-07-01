You use widget templates ability to change the appearance of the widget in Sitefinity. Every widget has a built-in templates, with which it is packaged in one and the same assembly. With Feather  you can override the default widget template by a simple procedure. You need to place the physical file (either a CSS, JavaScript, HTML, or other file) in a specific location inside the _SitefinityWebApp_ project structure. Sitefinity searches for this location and if the system finds any of the above-mentioned files, they replace the default widget template. The location depends on the built-in ASP.NET MVC view engines. By default ASP.NET MVC comes with [WebFormViewEngine](http://msdn.microsoft.com/en-us/library/system.web.mvc.webformviewengine%28v=vs.118%29.aspx) and  [RazorViewEngine](http://msdn.microsoft.com/en-us/library/system.web.mvc.razorviewengine%28v=vs.118%29.aspx). The following article describes how to change the built-in widget template according to the view engine you are using. 

By default, all MVC-oriented logic must reside in the _Mvc_ folder in the _SitefinityWebApp_ project. This folder is created automatically by Sitefinity in your web application. Once you [Install the Feather project](https://github.com/Sitefinity/feather/wiki/Getting-Started), the new MVC widgets appear in the _Toolbox_ sidebar on Sitefinity pages. 

Follow the steps below to modify the default template of the _ContentBlock_ widget that uses the RazorViewEngine:


1. In Visual Studio, open your _SitefinityWebApp_ project and click _Mvc >> Views_. Create a new folder and name it _ContentBlock_.

  __NOTE__: The name of the folder must correspond to the name of the widget whose template you want to change. In case you need to change the template of the _Navigation_ widget, for example, you must name the folder _Navigation_.
2. Open the context menu of the _ContentBlock_ folder and add new file with name _Default.cshtml_
   The name of the file must be _Default_ because the _ContentBlockController_ renders a view named _Default_. The extension _.cshtml_ is valid for Razor view engine. For any other widget the name of the newly created file should match the name of the template that you are trying to replace.
3. Put a sample text inside, for example: _Testing new template_.
4. Build the solution and run it.
5. Create a new page in Sitefinity.
6. From the _MvcWidgets_ toolbox section, drag the _ContentBlock_ widget. 

As a result, the _Testing new template text is displayed_.
