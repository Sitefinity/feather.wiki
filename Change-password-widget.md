Use the _Change password_ widget to allow your users to change their password.

## Configure the Change password widget  
1. Create a new page and add the Change password widget on it.
1. Open widget's designer to edit it.
1. Select option for _After change users will be redirected to..._.  
_Show message_ is selected by default. If you like to open another page after user's password is changed, then select _Open a specially prepared page..._. Use _Select_ button to open the page selector and select a page.
1. Select template for _Change password_ widget from _Template_ dropdown.
1. To apply styling to the Search box widget, expand More options and set Style and CSS classes. CSS classes are applied to the div element that contains the Search box widget.  
In case you created predefined styles, you can use the Style dropdown menu, which lists your predefined styles. For more information about predefined styles, see [Adding predefined styles to widget](https://github.com/Sitefinity/feather/wiki/Adding-predefined-styles-to-widget)  

### Create new widget templates
### From the backend  
To create a new widget template for the _Change password_ widget in the backend:  
1. Navigate to Design -> Widget Templates -> Create a template.  
2. From the dropdown menu, choose Change password (MVC).  
The name of your template must start with **ChangePassoword.**  
Once you create the new template, you can use it when you open the _Change password_ widget for editing.  

### In the file system  
You can also create a new widget template by adding it directly into the file system:  
1. Navigate to the project folder -> ~\MVC\Views.  
2. Create a _ChangePassword_ folder.  
3. Add a new view as a .cshtml file with "ChangePassword." in its name.  
Once you create the new template, you can use it when you open the _Change password_ widget for editing.