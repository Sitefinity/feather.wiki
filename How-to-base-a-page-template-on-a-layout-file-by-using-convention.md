* Navigate to the ~/Mvc/Views/Layouts/ folder inside your project. If the Layouts folder does not exist you need to create it.
* Create a new cshtml file with a name matching the name of the pure mvc page template you want to base on this layout file. For example if the page template name is mypagetemplate the name of the file will be mypagetemplate.cshtml
* Open the cshtml file you just created and paste the following markup:

```HTML
@using Telerik.Sitefinity.Frontend.Mvc.Helpers
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title></title>
</head>
<body>
    <h1>Template based on Layout file by convention</h1>
    @Html.SfPlaceHolder("Contentplaceholder1")
</body>
</html>
```
* Save the file and you are done. If you navigate to the page template inside Sitefinity you will see that the page template is now based on this layout file. 
