You can retrieve the URL to an embedded resource using the ResourceHelper's static method *GetWebResourceUrl*. For instance this gives you the flexibility to register embedded resources using some of the popular client loading frameworks. 

*GetWebResourceUrl* method gets a URL reference to a resource. If CDN is enabled it gets the resource from CDN. Otherwise it gets the resource embedded in “Telerik.Sitefinity.Resources” assembly.

The following line registers jQuery in the MVC view:

 ```
@using Telerik.Sitefinity.Frontend.Mvc.Helpers; 
@Html.Script(ResourceHelper.GetWebResourceUrl(ScriptRef.JQuery))
 ```