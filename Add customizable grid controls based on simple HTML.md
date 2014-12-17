Feather comes with new set of grid controls based on Bootstrap that will help you customize your layout by dragging them on your pages.
When you install Feather you will notice the new section named “Bootstrap grid widgets” in your toolbox full with grid widgets ready to use. 

Aside from Bootstrap grid widgets you can take advantage of different sets of grid widget provided in our packages:
https://github.com/Sitefinity/feather-packages 
https://github.com/Sitefinity/feather/wiki/Feather-resource-packages 

### How to use build in widgets from custom packages:

For example you can use build-in grid widgets from SemanticUI package - go to Sitefinity backend and register the widgets that you want in the toolbox:

1.	Go to _Sitefinity backend->Administration->Settings->Advanced->Toolboxes->PageLayouts->Sections_ and create new section named "SemanticUIGrids" and with _Title_ “SemanticUI grid widgets”

2.	Add tools for this section with the following values:

    _Control CLR Type of Virtual Path :_
    Telerik.Sitefinity.Frontend.GridSystem.GridControl, Telerik.Sitefinity.Frontend

    _Layout Template:_
    ~/Frontend-Assembly/Telerik.Sitefinity.Frontend/GridSystem/Templates/myTemplateName.html

    Enter _Name_ and _Title_.

The control is ready to use.

** Please notice that the layout template path should be the same no matter of the concreate package that you use. Feather will automatically resolve the actual path of the grid template depending on the current package that you use. 

### How to create custom grid widget:

You can create custom grid widgets by adding the .html file for it inside the following folder

_SitefinityWebApp\ResourcePackages\ **[My package name]**\GridSystem\Templates_

Then register the newly added grid widget in the toolbox just as explained above.

