When developing your *Feather* widget templates you may want to reference popular client frameworks and libraries.
  
*Feather* provides you with the ability to retreive the URL to an embedded resource. To do this you can use the **GetWebResourceUrl** method of the **ResourceHelper** class. 

The following example registers *jQuery* in your MVC view:
 ```
@using Telerik.Sitefinity.Frontend.Mvc.Helpers; 
@Html.Script(ResourceHelper.GetWebResourceUrl(ScriptRef.JQuery))
 ```

Depending on whether your project is configured to use *CDN*, the **GetWebResourceUrl** method gets the resource from one of the following places: 
- From the *CDN*.  
- From the resources embedded in *Telerik.Sitefinity.Resources* assembly.

To enable the use of *CDN* in your project:  
 1. Open *Sitefinity*'s backend
 2. Navigate to *Administration* > *Settings* > *Advanced* > *Pages* > *Script Manager*. 
 3. Check the *Enable CDN* checkbox. 
 4. Click *Save changes*. 