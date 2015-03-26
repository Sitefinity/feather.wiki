Using CSS styling, JavaScript logic, and jQuery support is a part of the process of developing your MVC views. Thus, your custom functionality is styled and presented according to your requirements. You can add JavaScript, CSS, and Sitefinity’s built-in jQuery resources. All resources will be moved (style sheets in the **head** tag and scripts in the end of the **body** tag), unless you specify that you don't want them moved.

You should use the **@Html.Script** or **@Html.StyleSheet** method to register resources in MVC views.  **@Html** is an ASP.NET MVC helper method. For more information, see [HTMLHelper methods](http://msdn.microsoft.com/en-us/library/system.web.mvc.htmlhelper_methods%28v=vs.118%29.aspx).
**Script** and **StyleSheet** methods are part of the Feather helper methods inside the Telerik.Sitefinity.Frontend assembly. 

###Use Sitefinity's built-in jQuery

You can use the Sitefinity built-in jQuery library (version 1.8.3) to further customize the default Sitefinity functionality without the need to refer or register jQuery as an additional resource. The following line registers jQuery in the MVC view:

 ```
@Html.Script(ScriptRef.JQuery)
 ```

In the sample above, ScriptRef is a special enumerator class, part of the Sitefinity assembly with several predefined libraries which you could easily register as *JQuery*, *MicrosoftAjax*, *KendoAll*, *JQueryCookie*, *JQueryFancyBox* etc. 

###Preserve resource location

Both **Script** and **StyleSheet** take optional parameter **preserveLocation** which indicates if the resource should be moved (to the head for style sheets or to the bottom for scripts) or left on the place you inserted it. The following lines register resource, which will preserve it's location in the markup:

```
@Html.Script("http://netdna.bootstrapcdn.com/bootstrap/3.0.3/js/bootstrap.min.js", preserveLocation : true)
@Html.StyleSheet("http://netdna.bootstrapcdn.com/bootstrap/3.0.3/css/bootstrap.min.css", preserveLocation : true)
```

###Register other JavaScript libraries

To correctly include a version of jQuery that is different than the built-in version, you need to:

* Use the jQuery.noConflict() method to wrap your custom JavaScript logic
* Include the specific JQuery library as shown below:

 ```
@Html.Script("http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js")
 ```

The same way you can register any other Resource libraries (just pointing the full url from cdn). The following snippet registers bootstrap library:

 ```
@Html.Script("http://netdna.bootstrapcdn.com/bootstrap/3.0.3/js/bootstrap.min.js")
@Html.StyleSheet("http://netdna.bootstrapcdn.com/bootstrap/3.0.3/css/bootstrap.min.css")
 ```

###Take advantage of the Feather routing when registering resources

If you want to reference out-of-the-box MVC controls resources that come with Feather, you can use the following snippet:

 ```
@Html.Script(Url.WidgetContent(scriptPath))
@Html.StyleSheet(Url.WidgetContent(stylesPath))
 ```

Feather will first search the resource in the resource packages folder.If your views are using one of the resource packages - Bootstrap, Foundation, Semantic UI, etc, it's recommended to add the resource files as nearest to the views. For example:

~/ResourcePackages/Foundation/js/foundation.init.js
~/ResourcePackages/Foundation/css/foundation.css

In order to register the foundation resource in the view, you must use the following code:

 ```
@Html.Script(Url.WidgetContent("js/foundation.init.js"))
@Html.StyleSheet(Url.WidgetContent("css/foundation.css"))
 ```

In case you have based your page on the Foundation package Feather will search the ~ResourcePackages/Foundation folder with biggest priority for this resource. Next, Feather will look for the resourcein the SitefinityWebApp and if it is not presented there, finally it will search the embedded resources for it.

Likewise you can use the following code to resolve resources from the MVC folder:

 ```
@Html.Script(Url.WidgetContent("Mvc/Scripts/Navigation.js"))
@Html.StyleSheet(Url.WidgetContent("Mvc/Styles/Navigation.css"))
 ```

###Register resources from another assembly

If you placed your script in another assembly, you can register it in the MVC view using the code below:

 ```
@Html.Script("type", "embeddedScriptPath")
@Html.StyleSheet("type", "embeddedStyleSheetPath")
 ```

The type here should be the full namespace to the class and embeddedScriptPath / embeddedStyleSheetPath is the full assembly name of the resource.