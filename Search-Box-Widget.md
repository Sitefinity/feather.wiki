Use this widget to give the opportunity to your users to search for a content in the website. If you drop the Search Box widget on the page, a text box for entering search keywords will appear.

**PREREQUISITES**: You have created at least one search index. For more information, see [Administartion: Create search indexes](http://docs.sitefinity.com/administartion-create-search-indexes).

## Configure Search Box widget
To configure the Search Box widget perform the following:

1. Drag the widget on your page
2. Click Edit button in the upper-right corner of the widget.  
    The Search Box designer window appears.  
3. In the *Where to search?* dropdown box select the search index, which you want to use for this search box.  
    The search index is a predefined set of search content. For example, you can create a search index that contains all news. When a user enters a search word, it will be applied to all news items on your website.  
    You can manage search indexes in *Administration > Search indexes*  
4. In *Where to display search results?* you must select the page where the search results will be displayed.  
    You can select the same page, where the search box is located, or you can select a different page.  
    To select a page, perform the following:
  1. Click *Select a page…* button.  
  2. From the list of pages that appears, select a page and click *Done selecting*.  
    The page appears in Search window. If you want to change it, click *Change* button.  
  3. **IMPORTANT**: The page, where you choose to display the search results, must have the *[Search results widget](http://some-url)* added to it.

5. Click *Save*  
    The designer window closes and the *Search box* widget is configured to display the search box.  

## Advanced options
You can specify additional properties to the control by clicking the Advanced button in the designer.
* *DisableSuggestions*  
    If you enter true, Sitefinity disables listed suggestions while typing in the search box.
* *SuggestionFields*  
    Lists the fields to be used in the search suggestions. You must also include these fields in the search index.