Using CSS styling, JavaScript logic, and jQuery support is a part of the process of developing your MVC views. Thus, your custom functionality is styled and presented according to your requirements. Placing your resources in the right place is also of great importance (styles in the head tag and scripts on the bottom of the body tag, for example). ASP.NET MVC Sections are a great solution to this problem and now this feature is also available in Feather. 

You must use the **@Html.Section** method to register sections in layout files. **@Html** is an ASP.NET MVC helper method. For more information, see [HTMLHelper methods](http://msdn.microsoft.com/en-us/library/system.web.mvc.htmlhelper_methods%28v=vs.118%29.aspx).
**Section** method is part of the Feather helper methods inside the Telerik.Sitefinity.Frontend assembly.

###Register Feather's Section

You can place the Section anywhere on your layout file, and afterwards it will be replaced by all referenced resources for that section. The following code creates a new section:

```
@Html.Section("main")
```

Note that regardless of the position of the resources, registered via the **@Html.Script** and **@Html.StyleSheet** helper methods (see more information [here](https://github.com/Sitefinity/feather-docs/wiki/Refer-to-resources-inside-MVC-views)), they will be rendered inside this section. This means that you can register resources above the section and still have them in the correct place when the page is rendered.
Note that if a resource is registered to render in a specific section and this section is afterwards renamed or deleted, the resource registration will throw an exception.

###Default Feather's Sections

If you use the standard feather resource packages, 3 sections are available out of the box - 'head' (just before the closing head tag), 'top' (just after the opening body tag) and 'bottom' (just before the closing body tag). It is strongly advised not to remove those sections. 