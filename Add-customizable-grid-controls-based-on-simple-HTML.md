Feather comes with new set of HTML grid controls that will help you customize your layout by dragging them on your pages.
When you install Feather you will notice the new sections named “Bootstrap grid widgets”, "Foundation grid widgets", "SemanticUI grid widgets" in your toolbox full with grid widgets ready to use. 

We ship these grid widgets with our Resource packages, and grid widgets for every package are design to follow recommendations of the particular frontend framework. This way you can take advantage of different sets of grid widget to arrange your pages directly using the capabilities of the frontend frameworks. 

More information about resource packages in Feather check these links:
https://github.com/Sitefinity/feather-packages 
https://github.com/Sitefinity/feather/wiki/Feather-resource-packages 


### How to create custom grid widget:

You can create custom grid widgets by adding the .html file for it inside the following folder

_SitefinityWebApp\ResourcePackages\ **[My package name]**\GridSystem\Templates_

Then Feather will automatically add this new grid widget in the toolbox in section named **[My package name]**


### How to rename grid widget:

You can rename grid widget by simply renaming the corresponding file. Feather will automatically take care to rename it in the toolbox and over the pages where you already use it.

### Behavior when delete grid widget file:

In case grid widget file is deleted from the file system, error message will be rendered on the frontend to inform that the template cannot be found. The widgets that you have placed inside will not be displayed.