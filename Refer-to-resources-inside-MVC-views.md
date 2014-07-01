Feather provides functionality for overriding resource files that are used in views. A resource that is embedded inside an assembly can be easily overridden by creating a file with the same name in a corresponding folder under the application root folder.

In this topic you will learn how to take advantage of this functionality.

In Feather, there is an additional helper method for MVC views, called _WidgetContent_, an extension of _UrlHelper_. This method resolves virtual paths and URLs similar to the way that [UrlHelper.Content](http://msdn.microsoft.com/en-us/library/system.web.mvc.urlhelper.content(v=vs.118).aspx) method resolves URLs when using ASP.NET MVC. 

In the cases below, the _WidgetContent_ method returns the same output as the UrlHelper.Content method:

For the following cases it will have the same output as _Url.Content_:

```HTML
<script src='@Url.WidgetContent("~/Mvc/Scripts/Angular/angular-route.js")'></script>
```
```HTML
<script src='@Url.WidgetContent("/Mvc/Scripts/Angular/angular-route.js")'></script>
```
```HTML
<script src='@Url.WidgetContent("http://www.sitefinity.com")'></script>
```

To take advantage of the _Url.WidgetContent_ method, do not put  "~/" or "/" in the beginning of the path.

```HTML
<script src='@Url.WidgetContent("Mvc/Scripts/Angular/angular-route.js")'></script>
```

This way, Feather will infer the location of the resource file dynamically based on the current context. It might be file inside a package, on the application root or embedded inside the assembly of the widget that is being rendered.
For details read [“Feather resource packages”](https://github.com/Sitefinity/feather/wiki/Feather-resource-packages) and [“VirtualFile structure explained”](https://github.com/Sitefinity/feather/wiki/VirtualFile-structure-explained).