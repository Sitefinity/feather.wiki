# Getting started for front end developers

## How to use Feather widgets
Feather widgets are standard MVC widgets which can be found in the widgets' toolbox. You can drag them on a page or a template like any other widget. 
Each Feather widget has options in the UI for update of its preferences. For example, the News widget has options for selecting which news to display, how to sort them and how many news items should be rendered. Here's an example of how the options dialog looks like:

![News option dialog](images/news-options-dialog.png)

## Widgets in the file system
Front end developers have always wanted full control over the rendered HTML. This was also one of our key goals when developing Feather and we're happy to provide you with the ability to modify the markup of the Feather widgets according to your preferences.

All of the widget templates are located in the `ResourcePackages` folder in the root of your project. In it we have three subfolders - one for each front end framework we officially support - Bootstrap, Foundation and SemanticUI.

### Editing a widget template
Let's say you're using the Bootstrap package and want to modify the markup of the news widget. 
Here's what you need to do:
1. Go to `%project-root%/ResourcePackages/Bootstrap/MVC/Views/News`
2. Choose which template you want to edit - Detail or List
3. Edit the file and save it
4. Refresh the browser

That's all you need to do! No rebuilding the project and no DLL replacement.

### Creating a widget template
Creating a widget template is just as easy:
1. Go to `%project-root%/ResourcePackages/Bootstrap/MVC/Views/News`
2. Duplicate the List template if you want to change the List view or the Details template if you want to change the Details view
3. Give a name to the new file, keeping in mind the following structure - List.XXXXXX.cshtml or Detail.XXXXXX.cshtml, respectively
4. Open the file, make your changes and save
5. Open the CMS and you'll see that your new template appears in the Templates dropdown  [[image of the news designer with the templates dropdown opened]]
6. Select the template from the dropdown and hit "Save"

Voilà! Click `Save`, publish the page and you'll see the that the new template is now applied to the widget. 


That's how easy it is to use the widget, modify them and create new templates.