## How to use Feather widgets
_Feather_ widgets are standard MVC widgets found in the widgets' toolbox that can be placed on a page or a template to perform different functionality. 
Each _Feather_ widget provides options for configuring its preferences in the UI. For example, the _News_ widget has options for selecting which news to display, how to sort them and how many news items should be rendered on the page. Here's an example of how the options dialog looks like:

![News option dialog](Documentation/Images/news-options-dialog.png)

## Widgets in the file system
Front end developers have always wanted full control over the rendered HTML. This was also one of our key goals when developing _Feather_ and we're happy to provide you with the ability to modify the markup of the _Feather_ widgets according to your preferences.

All _Feather_ widget templates are located in the `ResourcePackages` folder in the root of your project. There you can find a folder for each front end framework, officially supported by _Feather_:
* _Bootstrap_
* _Foundation_
* _SemanticUI_

For more information regarding frontend frameworks see [Frameworks integration](Frameworks-integration).

### Editing a widget template
If you are using the _Bootstrap_ package and you want to modify the markup of the _News_ widget you need to perform the following steps:

1. Go to `%project-root%/ResourcePackages/Bootstrap/MVC/Views/News`
2. Choose which template you want to edit - _Detail_ or _List_
3. Edit the file and save it
4. Refresh the browser

As a result the template of the _News_ widget is changed without the need to rebuild the project and replace DLL files.

### Creating a widget template
Creating a widget template is just as easy:

1. Go to `%project-root%/ResourcePackages/Bootstrap/MVC/Views/News`
2. Duplicate the _List_ template if you want to change the _List_ view or the _Details_ template if you want to change the _Details_ view
3. Give a name to the new file, keeping in mind the following structure - _List.[ViewName].cshtml_ or _Detail.[ViewName].cshtml_, respectively
4. Open the file, make your changes and save
5. Open the CMS and you'll see that your new template in the templates dropdown
![Templates dropdown](Documentation/Images/templates-dropdown.png)
6. Select the template from the dropdown and click _Save_

After you publish the page the new template is applied to the widget.