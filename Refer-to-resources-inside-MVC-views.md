Using CSS styling, JavaScript logic, and jQuery support is a part of the process of developing your MVC views. Thus, your custom functionality is styled and presented according to your requirements. You can add JavaScript, CSS, and Sitefinity’s built-in jQuery resources.

You must use the **@Html.Script** method to register scripts and **@Html.StyleSheet** in MVC views.  **@Html** is an ASP.NET MVC helper method. For more information, see [HTMLHelper methods](http://msdn.microsoft.com/en-us/library/system.web.mvc.htmlhelper_methods%28v=vs.118%29.aspx).
**Script** and **StyleSheet** methods are part of the Feather helper methods inside the Telerik.Sitefinity.Frontend assembly.

###Use Feather's Sections

You can use the Feather sections to specify where on your page you want to render the referenced resources. Both **@Html.Script** and **@Html.StyleSheet** helper methods have an overload for accepting a section name. The code bellow registers 2 scripts and 1 style sheet in the sections 'top', 'bottom' and 'head':

 ```
@Html.Script(ScriptRef.JQuery, "top")
@Html.Script(Url.WidgetContent("Mvc/Scripts/LoginStatus/login-status.js"), "bottom")
@Html.StyleSheet(Url.WidgetContent("~/ResourcePackages/Bootstrap/assets/dist/css/styles.min.css"), "head")
 ```

Note that if you specify a section name and this section doesn't exist an exception will be thrown. You can also use the 3rd overload of the helper methods to suppress the exception throwing. The code bellow will not throw an exception:

 ```
@Html.Script(ScriptRef.JQuery, "fakeSection", false)
 ```

If you use the standard feather resource packages, 3 sections are available out of the box - 'head' (just before the closing head tag), 'top' (just after the opening body tag) and 'bottom' (just before the closing body tag). You can learn more about For more information about Feather's sections, see [Using Sections](https://github.com/Sitefinity/feather-docs/wiki/Use-Sections-for-resources).

###Use Sitefinity's built-in jQuery

You can use the Sitefinity built-in jQuery library (version 1.8.3) to further customize the default Sitefinity functionality without the need to refer or register jQuery as an additional resource. The following line registers jQuery in the MVC view:

 ```
@Html.Script(ScriptRef.JQuery)
 ```

In the sample above, ScriptRef is a special enumerator class, part of the Sitefinity assembly with several predefined libraries which you could easily register as *JQuery*, *MicrosoftAjax*, *KendoAll*, *JQueryCookie*, *JQueryFancyBox* etc. 

###Register other JavaScript libraries

To correctly include a version of jQuery that is different than the built-in version, you need to:

* Use the jQuery.noConflict() method to wrap your custom JavaScript logic
* Include a specific resource as shown below:

 ```
@Html.Script("http://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js")
@Html.StyleSheet("https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css")
 ```

###Take advantage of the Feather routing when registering resources

If you want to reference out-of-the-box MVC controls resources that come with Feather, you can use the following snippet:

 ```
@Html.Script(Url.WidgetContent(scriptPath))
@Html.StyleSheet(Url.WidgetContent(stylesheetPath))
 ```

Feather will first search the script or style sheet in the resource packages folder.If your views are using one of the resource packages - Bootstrap, Foundation, Semantic UI, etc, it's recommended to add the script or style sheet files as nearest to the views. For example:

~/ResourcePackages/Foundation/js/foundation.init.js
~/ResourcePackages/Foundation/css/foundation.css

In order to register the foundation script and stylesheet in the view, you must use the following code:

 ```
@Html.Script(Url.WidgetContent("js/foundation.init.js"))
@Html.StyleSheet(Url.WidgetContent("css/foundation.css"))
 ```

In case you have based your page on the Foundation package Feather will search the ~ResourcePackages/Foundation folder with biggest priority for this script or style sheet. Next, Feather will look for the resource in the SitefinityWebApp and if it is not presented there, finally it will search the embedded resources for it.

Likewise you can use the following code to resolve resources from the MVC folder:

 ```
@Html.Script(Url.WidgetContent("Mvc/Scripts/Navigation.js"))
@Html.StyleSheet(Url.WidgetContent("Mvc/Scripts/Navigation.css"))
 ```

###Register scripts and style sheets from another assembly

If you placed your script in another assembly, you can register it in the MVC view using our **@Url.EmbeddedResource** helper. **@Url** is an ASP.NET MVC helper method. For more information, see [UrlHelper methods](https://msdn.microsoft.com/en-us/library/system.web.mvc.urlhelper%28v=vs.118%29.aspx). **EmbeddedResource** method is part of the Feather helper methods inside the Telerik.Sitefinity.Frontend assembly. The code below registers embedded script and style sheet from another assembly:

 ```
@Html.Script(Url.EmbeddedResource("Telerik.Sitefinity.Resources.Reference", "Telerik.Sitefinity.Resources.Scripts.jquery.ui.map.js"))
@Html.StyleSheet(Url.EmbeddedResource("Telerik.Sitefinity.Resources.Reference", "Telerik.Sitefinity.Resources.Styles.all.css"))
 ```

The first parameter of the *@Url.EmbeddedResource** helper method (type) is the full namespace to the class and the second parameter (path) is the full assembly name of the script.