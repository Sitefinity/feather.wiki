Use the _Search results_ widget to configure where and how to display the results of a search that a user performed on your website.

**PREREQUISITES**: You have created at least one search index and have added the [Search box](https://github.com/Sitefinity/feather/wiki/Search-Box-Widget) widget somewhere on your website.

To configure the _Search results_ widget, perform the following:

1. After you have dragged the _Search results_ widget on your page, click _Edit_ button in the upper-right corner of the widget.  
The _Search Results_ window appears.  
2. Select one of the following:
  * _Use paging_  
This option divides the list on pages up to 20 items per page. You can change number of items per page setting.
  * _Use limit_  
This option shows only limited number of items. Default number of items is 20 items in total and you can change it. 
  * _No limit and paging_  
This option shows all published items at once.
3. Select sort option from _Sort results_ dropdown  
Default value of Sort results is _Most relevant results on top_. You can change sorting option to _Newest first_ or _Oldest first_.  
4.Check _Allow users to sort results_ if you wish user to be able to change sort results option on frontend.  
This option enables dropdown with sorting option on a frontend page with _Search results_ widget.   
5. Under _Template_ select the template which is used to display the search results on the page.  
_Templates_ dropdown lists all _Search results_ widget templates created from Sitefinity backend and all Search results views created under MVC\View folder of your Sitefinity project.  
  * Create Search results widget template from Sitefinity backend  
To create news widget template for _Search results_ widget go to _Design > Widget Templates > Create a template_. Select _SearchResults (MVC)_ from _This template is applied to..._ dropdown, enter template and template name.  
  * Create Search results views under MVC\View folder of Sitefinity project  
To create new view for _Search results_ widget go to MVC\View folder of your Sitefinity project. Create new folder with "SearchResults" name under View folder. Add new .cshtml file with "SearchResults" in its name.  
6. Apply styling to _Search results_ widget:  
Expand _More options_ and set _Style_ and _CSS classes_. CSS classes are applied to the _div_ element containing _Search results_ widget.  
In case you have created predefined styles, _Style_ dropdown is enabled and lists all your predefined styles.
For more information about predefined styles, see [Adding predefined styles to widget](https://github.com/Sitefinity/feather/wiki/Adding-predefined-styles-to-widget)  
7. When you are finished, click Save.  

The _Search results_ window closes and the _Search results_ widget is configured to display the search results.  