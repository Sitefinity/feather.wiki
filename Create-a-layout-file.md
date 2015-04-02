Feather  provides the functionality to [use MVC layout files in Sitefinity page templates](https://github.com/Sitefinity/feather/wiki/Page-templates-based-on-layout-files-with-Feather). To take advantage of this you have to create a file with specific structure in a specific folder. This article will help you get started with creating layout files that are usable by Feather.

1. In Visual Studio, open your SitefinityWebApp project and click _MVC >> Views_.
2. Create new folder and name it _Layouts_.
3. Open the context menu of the Layout folder and select Add >> Code File.
4. Name the file the same way you name your page template. 
   For example, if the page template name is _mypagetemplate_, you name of the layout file _mypagetemplate.cshtml_ 

   __NOTE__: The file extension of the layout file depends on the type of view engine you are using. For example, when using Razor view engine, you need to have a _.cshtml_ layout file extension. 

   __NOTE__: Replace all special characters in the file name with an underscore “_”.

Open the layout file you just created and paste the following markup:

```HTML
@using Telerik.Sitefinity.Frontend.Mvc.Helpers
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title></title>
</head>
<body>
    <h1>Template based on Layout file by convention</h1>
    <div class="sfPublicWrapper" id="PublicWrapper">
        @Html.SfPlaceHolder("Contentplaceholder1")
        @Html.SfPlaceHolder("Contentplaceholder2")
        @Html.SfPlaceHolder("Contentplaceholder3")
    </div>
</body>
</html>
```
In the markup above, you specify the following layout file content:
* Using directive for the Telerik.Sitefinity.frontend.Mvc.Helpers namespace
* Document type tag: <!DOCTYPE html>
* Head tag
* Body tag
* Couple of content placeholders inside the Body tag which you create by using a helper method @Html.SfPlaceHolder(). The helper method accepts the name of the placeholder as an optional parameter.

Save the file. 


