You use the _Search results_ widget to configure where and how to display the results of a search that a user performed on your website.

**PREREQUISITES**: You created at least one search index and added the [Search box](https://github.com/Sitefinity/feather/wiki/Search-Box-Widget) widget somewhere on your website.

##Configure the Search results widget

1. Drag and drop the _Search results_ widget on a page of your choice. 
2. In the upper-right corner of the widget, click the _Edit_ button to open the widget designer.  
3. Select one of the following options:
  * _Use paging_  
This option divides the search results list in several pages. Each page contains up to 20 items. You can change the number of items per page.
  * _Use limit_  
This option shows only a limited number of search result items. The default number of items is 20 items in total. You can change the total number of items displayed. 
  * _No limit and paging_  
This option shows all published items at once.
4. From the _Sort results_ dropdown menu, select the option you want to use.  
By default, the most relevant results are listed on top of the list. You can change this default sorting behavior to _Newest first_ or _Oldest first_.  
5. To enable users to change the default sorting behavior on the frontend, select the _Allow users to sort results_ checkbox.  
6. Under _Template_, select the template you want to use to display the search results on the page.  
The _Templates_ dropdown menu lists all _Search results_ widget templates created from Sitefinity backend and all *Search results* views created in the file system.  
7. To apply styling to _Search results_ widget, expand the _More options_ and set _Style_ and _CSS classes_. 
CSS classes are applied to the _div_ element containing _Search results_ widget.  
In case you created predefined styles, you can see the _Style_ dropdown menu listing all your predefined styles.
For more information about predefined styles, see [Adding predefined styles to widget](https://github.com/Sitefinity/feather/wiki/Adding-predefined-styles-to-widget)  
8. Click *Save*.  

##Create a new widget template  
###From the backend  
To create new widget template for _Search results_ widget from the backend:
1. Navigate to _Design > Widget Templates > Create a template_. 
2. Exapnd the _This template is applied to..._ dropdown menu and select _SearchResults (MVC)_.
3. Enter a template and template name. 

    **NOTE:** The template name must start with *SearchResults*.  

###In the file system  
To create a new view for the _Search results_ widget:
1. Navigate to ~MVC\View folder of your Sitefinity project. 
2. Under the *View* folder, create a new folder, named *SearchResults*.
3. Add a new **.cshtml** file. The name of the file must start with *SearchResults*.  

This is a link to the current Search results razor template, that ships with Feather.
https://github.com/Sitefinity/feather-widgets/blob/master/Telerik.Sitefinity.Frontend.Search/Mvc/Views/SearchResults/SearchResults.cshtml
