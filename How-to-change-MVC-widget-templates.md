Widgets usually come packaged in an assembly and their templates are embedded in it. You can easily override the embedded templates by placing a physical file at an appropriate location inside the web application file structure. Sitefinity will make sure to search this location and take the files in them with a higher priority than the embeded resources served with the widget assemblies. The location depends on the built-in ASP.NET MVC view engines. By default you should have WebFormViewEngine and RazorViewEngine. 

View templates are expected to be at `~/Mvc/Views/[Controller Name]/[View Name].[extension]`. Sitefinity creates the "Mvc" folder iby default.

For example if you want to change the template of the Content Block widget you should have a new template added here:
`~/Mvc/Views/ContentBlock/Default.cshtml`
It's "Default.cshtml" because the ContentBlockController renders a view named "Default".