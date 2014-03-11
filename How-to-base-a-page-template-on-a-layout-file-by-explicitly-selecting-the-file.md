* Navigate to the ~/Mvc/Views/Layouts/ folder inside your project. If the Layouts folder does not exist you need to create it.
* Create a new cshtml file.
* Open the cshtml file you just create and paste the following markup:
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
* Save the file. 
* Go the templates page inside your Sitefinity site.
* From the action menu of the pure mvc page template, you want to base on the layout file, choose the "_Base On Template_" option.
* Press the "_Select you own layout file_" button.
* The layout file will be listed. Choose it and press "_Use selected_" button.
* Press the "_Done_" button and you are ready to use your page template which is now explicitly base on the layout file.
