Use the _Tags_ widget to display tags on your page. The tags are then used to filter content. By clicking different tags from the list of tags displayed on the webpage, the user can filter the content on the page.

For more information about when and how to use tags, see [Use tags](http://docs.sitefinity.com/use-tags).

###Configure the Tags widget

After you have dragged the _Tags_ widget on your page you must configure it which tags to display.

To do this, click _Edit_ button in the upper-right corner of the widget. In the Tags window that appears, configure the following:

* _All tags_  
All tags will be displayed in the list.

* _Selected tags..._  
A custom selection of tags is displayed.
To select one or more tags you want to display, click the *Select* button.

* _Only tags used by content type..._  
A custom selection of tags is displayed. Only tags assigned to the selected content type will be displayed in the list.

* _Show item count_  
Shows the count of the item to which the tag is assigned.

* _Show empty tags_  
Shows also tags that are not assigned to an item.

* *Sort tags*  
By default, the tags are sorted by Title (A-Z). You can select a different sorting criterion:
	* *By Title (A-Z)*
	* *By Title (Z-A)*
	* *As set manually*  
    This option is available only when you selected specific tags using  *Selected tags…* option. If you select *As set manually*, tags are displayed in the selected order. 
	* *As set in Advanced mode*  
	To sort the list of tags by property that is not defined in the sort dropdown menu, you must add a new sorting expression in the designer’s *Advanced* mode. For example, to sort tags using the *Description* property of tags, navigate to *Advanced -> Model* and, for *SortExpression*, add *Description ASC*. As a result, in the sort dropdown menu, the *As set in Advanced mode* option is selected by default.

* _Template_  
Select the template you want to use to list tags on the webpage.
	* *SimpleList*  
The widget displays tags in a vertical list.
	* *TagCloud*  
The system tags in a horizontal list. The more items are tagged with a tag, the larger font the system uses to display this tag.
	* *CloudList*  
The system tags in a Vertical list. The more items are tagged with a tag, the larger font the system uses to display this tag.

* _CSS classes_  
Expand *More options* section to specify CSS file names and apply additional CSS classes to the *Tags* widget.

###Advanced settings

In *Advanced* settings, you specify individual properties of the widget:

* *IsEmpty*  
Defines whether empty link text will be displayed.

* *TemplateName*  
Gets the template you chose in the *Template* dropdown menu.

###Model settings

Model settings display all properties directly bound to the *Tags* widget model. Access these properties by clicking the *Model* button in *Advanced* settings.