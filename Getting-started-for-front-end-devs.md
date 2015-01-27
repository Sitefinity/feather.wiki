### Feather widgets: Overview
_Feather_ widgets are standard MVC widgets that you can find in the widget toolbox. You place the widgets on any page or template to add specific content or functionality. 
Each _Feather_ widget provides you with options to configure the widget's preferences in the user interface. For example, the _News_ widget has options for selecting which news to display, how to sort them, and how many news items are rendered on the page. Following is an example of how the options dialog looks like:

![News option dialog](Documentation/Images/news-options-dialog.png)

### Widgets templates: Overview
Feather enables you, as a frontend developer, to control the rendered HTML and modify the markup of _Feather_ widget templates according to your preferences.

All _Feather_ widget templates are located in the `ResourcePackages` folder in the root of your project. There is a dedicated folder for each frontend framework,  supported by _Feather_:

 - _Bootstrap_
 - _Foundation_
 - _SemanticUI_

For more information about frontend frameworks, see [Frameworks integration](Frameworks-integration).

### Edit widget templates
To edit widget templates, you do not need to open the file in Visual Studio and build the project and replace **.DLL** files to edit a widget template. You just need to edit the markup of the widget. 
In the following example, you are using the _Bootstrap_ package and you modify the markup of the _News_ widget. To do so:

1. Navigate to `%project-root%/ResourcePackages/Bootstrap/MVC/Views/News`
2. Choose the template you want to edit - _Detail_ or _List_.
3. Edit the file and save it.
4. Refresh the browser.

As a result, the template of the _News_ widget is changed.

### Create new widget templates

The following example demonstrates how to create new widget template when you are using the _Bootstrap_ package.
1. Navigate to the `%project-root%/ResourcePackages/Bootstrap/MVC/Views/News` folder.
2. Depending on what view you want to create, duplicate the:
- _List_ template to create a new _List_ view
- _Details_ template to create a new _Details_ view
3. Name the new file, keeping in mind the following structure: 
**_List.[ViewName].cshtml_** or **_Detail.[ViewName].cshtml_**, respectively
4. Open the file and make your changes. Save the file.

As a result, you can see the new widget template in the widget designer when you expand the _Template_ dropdown menu:
![Templates dropdown](Documentation/Images/templates-dropdown.png)
