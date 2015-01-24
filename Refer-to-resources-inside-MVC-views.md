Using CSS styling, JavaScript logic, and jQuery support is a part of the process of developing your MVC views. Thus, your custom functionality is styled and presented according to your requirements. You can add JavaScript, CSS, and Sitefinity’s built-in jQuery resources.

You must use the **@Html.Script** method to register resources in MVC views.  **@Html** is an ASP.NET MVC helper method. For more information, see [HTMLHelper methods](http://msdn.microsoft.com/en-us/library/system.web.mvc.htmlhelper_methods%28v=vs.118%29.aspx).
**Script** method is part of the Feather helper methods inside the Telerik.Sitefinity.Frontend assembly. 

###Use Sitefinity's built-in jQuery

You can use the Sitefinity built-in jQuery library (version 1.8.3) to further customize the default Sitefinity functionality without the need to refer or register jQuery as an additional resource. The following line registers jQuery in the MVC view:

 ```
@Html.Script(ScriptRef.JQuery)
 ```

In the sample above, ScriptRef is a special enumerator class, part of the Sitefinity assembly with several predefined libraries which you could easily register as *JQuery*, *MicrosoftAjax*, *KendoAll*, *JQueryCookie*, *JQueryFancyBox* etc. 

###Register scripts using ResourceHelper.GetWebResourceUrl

You can register scripts using ResourceHelper’s static method GetWebResourceUrl. The following line registers jQuery in the MVC view:

 ```
@Html.Script(ResourceHelper.GetWebResourceUrl(ScriptRef.JQuery))
 ```

This method gets a URL reference to a resource. If CDN is enabled it gets the resource from CDN. Otherwise it gets the resource embedded in “Telerik.Sitefinity.Resources” assembly.

###Register other JavaScript libraries

To correctly include a version of jQuery that is different than the built-in version, you need to:

* Use the jQuery.noConflict() method to wrap your custom JavaScript logic
* Include the specific JQuery library as shown below:

 ```
@Html.Script("http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js")
 ```

The same way you can register any other JavaScript libraries (just pointing the full url from cdn). The following snippet registers bootstrap library:

 ```
@Html.Script("http://netdna.bootstrapcdn.com/bootstrap/3.0.3/js/bootstrap.min.js")
 ```

###Take advantage of the Feather routing when registering resources

If you want to reference out-of-the-box MVC controls scripts that come with Feather, you can use the following snippet:

 ```
@Html.Script(Url.WidgetContent(scriptPath))
 ```

Feather will first search the script in the resource packages folder.If your views are using one of the resource packages - Bootstrap, Foundation, Semantic UI, etc, it's recommended to add the JavaScript files as nearest to the views. For example:

~/ResourcePackages/Foundation/js/foundation.init.js

In order to register the foundation script in the view, you must use the following code:

 ```
@Html.Script(Url.WidgetContent("js/foundation.init.js"))
 ```

In case you have based your page on teh Foundation package Feather will search the ~ResourcePackages/Foundation folder with biggest priority for this script. Next, Feather will look for the script in the SitefinityWebApp and if it is not presented there, finally it will search the embedded resources for it.

Likewise you can use the following code to resolve script from the MVC folder:

 ```
@Html.Script(Url.WidgetContent("Mvc/Scripts/Navigation.js"))
 ```

###Register scripts from another assembly

If you placed your script in another assembly, you can register it in the MVC view using the code below:

 ```
@Html.Script("type", "embeddedScriptPath")
 ```

The type here should be the full namespace to the class and embeddedScriptPath is the full assembly name of the script.

###Register styles in MVC views

Depending on whether you placed your css file in the MVC folder of the SItefinityWebApp or one of the resource packages, you can use the following way to register styles in MVC views:

 ```
<link rel="stylesheet" href='@Url.WidgetContent("Mvc/Scripts/Bootstrap/css/bootstrap.min.css")'>
 ```