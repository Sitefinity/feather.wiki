When developing your *Feather* widget templates you may want to reference popular client frameworks and libraries. *Feather* provides you with the ability to retreive the URL to an embedded resource. To do this you can use the **GetWebResourceUrl** method of the **ResourceHelper** class. 

Depending on whether *CDN* is enabled the **GetWebResourceUrl** method gets the resource from one of the following places: 
- From the *CDN*. 
- From the resources embedded in *Telerik.Sitefinity.Resources* assembly.

The following example registers *jQuery* in the MVC view:
 ```
@using Telerik.Sitefinity.Frontend.Mvc.Helpers; 
@Html.Script(ResourceHelper.GetWebResourceUrl(ScriptRef.JQuery))
 ```