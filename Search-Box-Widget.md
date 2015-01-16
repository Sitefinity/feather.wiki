You use the _Search box_ widget to enable users to search for content on your website. Once you drop the widget on a page, a text box for entering search keywords is displayed.

**PREREQUISITES**:
You created at least one search index. For more information, see [Administartion: Create search indexes](http://docs.sitefinity.com/administartion-create-search-indexes).

## Configure the Search box widget

1. Drag and drop the _Search box_ widget on a page.
2. In the upper-right corner of the widget, click the *Edit* button to open the designer of the Search box widget.  
3. Expand the *Where to search?* dropdown menu and select the search index you want to use for this search box.  
    The search index is a predefined set of search content. For example, you can create a search index that contains all news. When a user enters a search word, it is applied to all news items on your website.  
    **NOTE:** You can manage search indexes in *Administration > Search indexes*.  
4. Under *Where to display search results?*, click the *Select a page* button. 

5. From the list of pages, select a page and click *Done selecting*.  
    **NOTE:** You can select the page on which the search box is located, as well as any other page. You can also change the selected page later on. 
    
    **IMPORTANT**: You must add the *[Search results widget](https://github.com/Sitefinity/feather/wiki/Search-results-widget)* to the page that will display the search results.

6. Click *Save*.  
   
7. To apply styling to the _Search box_ widget, expand _More options_ and set _Style_ and _CSS classes_. 
CSS classes are applied to the _div_ element that contains the _Search box_ widget.  
In case you created predefined styles, you can use the _Style_ dropdown menu, which lists your predefined styles.
For more information about predefined styles, see [Adding predefined styles to widget](https://github.com/Sitefinity/feather/wiki/Adding-predefined-styles-to-widget)  

## Advanced options
You can specify additional properties of the _Search box_ widget by clicking the *Advanced* button in the designer. You can configure the following:
* *DisableSuggestions*  
    Enter **true**, so that Sitefinity disables listed suggestions while typing in the search box.
* *SuggestionFields*  
    Lists the fields to be used in the search suggestions. You must include these fields in the search index.

## Create new widget templates
### From the backend
To create a new widget template for the _Search box_ widget in the backend:
1. Navigate to  
_Design -> Widget Templates -> Create a template_. 
2. From the dropdown menu, choose *Search Box (MVC)*. 

    **NOTE:** The name of your template must start with *SearchBox*. 

Once you create the new template, you can use it when you open the _Search box_ widget for editing.

### In the file system
You can also create a new widget template by adding it directly into the file system:
1. Navigate to the project folder -> *~\MVC\Views*. 
2. Create a *SearchBox* folder.
3. Add a new view as a **.cshtml** file with "SearchBox" in its name. 
Once you create the new template, you can use it when you open the _Search box_ widget for editing.