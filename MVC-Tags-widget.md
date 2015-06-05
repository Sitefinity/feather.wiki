Use the _Tags_ widget to display tags on your page. The tags are then used to filter content. By clicking different tags from the list of tags displayed on the webpage, the user can filter the content on the page.

For more information about when and how to use tags, see [Use tags](http://docs.sitefinity.com/use-tags).

###Configure the Tags widget

After you have dragged the _Tags_ widget on your page you must configure it.

To do this, click _Edit_ button in the upper-right corner of the widget. In the _Tags_ window that appears, configure the following:

* _All tags_  
All tags will be displayed in the list.

* _Selected tags..._  
A custom selection of tags is displayed.
To select one or more tags you want to display, click the *Select* button.

* _Only tags used by content type..._  
A custom selection of tags is displayed. Only tags assigned to the selected content type items will be displayed in the list.

* _Show item count_  
The count of all items to which the tag is assigned is displayed.

* _Show empty tags_  
Tags that are not assigned to any item are displayed.

* *Sort tags*  
By default, the tags are sorted by Title (A-Z). You can select a different sorting criterion:
	* *By Title (A-Z)*
	* *By Title (Z-A)*
	* *As set manually*  
    This option is available only when you have selected specific tags using  *Selected tags…* option. If you select *As set manually*, tags are displayed in the selected order. 
	* *As set in Advanced mode*  
	To sort the list of tags by property that is not defined in the sort dropdown menu, you must add a new sorting expression in the designer’s *Advanced* mode. For example, to sort tags using the *Description* property of tags, navigate to *Advanced -> Model* and, for *SortExpression*, add *Description ASC*. As a result, in the sort dropdown menu, the *As set in Advanced mode* option is selected by default.

* _Template_  
Select the template you want to use to list tags on the webpage.
	* *SimpleList*  
The widget displays tags in a vertical list.
	* *TagCloud*  
The system tags in a horizontal list. The more items are tagged with a tag, the larger font the system uses to display this tag.
	* *CloudList*  
The system tags in a vertical list. The more items are tagged with a tag, the larger font the system uses to display this tag.

* _CSS classes_  
Expand *More options* section to specify CSS class names and apply additional CSS classes to the *Tags* widget.

###Display custom classification

To display a custom simple list classification, you can use the _Tags_ widget. After you have [created a custom classifications](http://docs.sitefinity.com/create-custom-classifications), perform the following:

1. Drag the _Tags_ widget on your page and click _Edit_ button in the upper-right corner of the widget.
2. Go to *Advanced -> Model*.
3. In _TaxonomyId_ property set the ID of the classification you want to display.
4. In _TaxonomyProviderName_ property, enter the provider name of the classification you want to display.
5. In _FieldName_ property, enter the name of the content type field that contains the classification.
6. Click _Save_.

###Advanced settings

In *Advanced* settings, you specify individual properties of the widget:

* *TemplateName*  
Gets the template you chose in the *Template* dropdown menu.

###Model settings

Model settings display all properties directly bound to the *Tags* widget model. Access these properties by clicking the *Model* button in *Advanced* settings.

* *BaseUrl*  
Gets the URL name of the page which content you want to filter using tags.  
This page can be either the same page on which the Tags widget is, or it can also be another page.
For example, you can display the tags on one page of your website, but if the user clicks a tag, the system opens another page and filters its content.  

**NOTE**: You enter the URL name in the following format _~/<URL name of page>_. For example, if the title of the page is _About us_, the automatically generated URL name is about-us (in case you have not changed it), then in _BaseUrl_ input field you enter _~/about-us_.

* *ContentId*  
Use this property if you want to show only tags that are assigned to a specific content item. To do this, specify the content item ID.  
For example, if you want to show only tags that are assigned to news item _News 1_, specify its ID in the _ContentId_ property and in *Only tags used by content type...* option select _News_.

* *ContentProviderName*  
If you have more than one provider added to the selected content type, you can use a provider different than the default one. To do this, specify the name of this provider.  
  **NOTE**: If you leave this property value empty, the default provider is used.

* *ContentTypeName*  
Gets the content type you chose in the *Only tags used by content type...* option:
	* *Telerik.Sitefinity.News.Model.NewsItem*  
	* *Telerik.Sitefinity.Blogs.Model.BlogPost*  
	* *Telerik.Sitefinity.Libraries.Model.Image*  
	* *Telerik.Sitefinity.Libraries.Model.Document*  
	* *Telerik.Sitefinity.Libraries.Model.Video*  
	* *Telerik.Sitefinity.Lists.Model.ListItem*  

* *CssClass*  
Gets and sets an additional CSS class.

* *DynamicContentTypeName*  
If you selected dynamic content type in *Only tags used by content type...* option , its content type name will be populated in this property.

* *FieldName*  
Gets the name of the property that contains the taxonomy.

* *SerializedSelectedTaxaIds*  
In case tags are specifically selected, the IDs of the selected tags are serialized and populated in this property. For example:
**["3f47d0b8-2d22-6e58-888c-ff0000bfc4e0"]**

* *ShowEmptyTaxa*  
Gets whether to show tags that are not assigned to any item.

* *ShowItemCount*  
Gets whether to show the count of all items to which the tag is assigned.

* *SortExpression*  
Adds additional sorting expression for the tags. The default value is **Title ASC**. 

* *TaxaToDisplay*  
Gets the value you selected in the *Which tags to display?* option:
	* *All*  
    This is the default option.
	* *Selected*
	* *UsedByContentType*

* *TaxonomyId*  
Specifies the taxonomy ID which taxons will be displayed. By default the selected taxonomy is _Tags_.

* *TaxonomyProviderName*  
If you have more than one provider added to the selected taxonomy, you can use a provider different than the default one. To do this, specify the name of this taxonomy provider.  
  **NOTE**: If you leave this property value empty, the default provider is used.

* *UrlKeyPrefix*  
Gets or sets the URL key prefix. Used when building and evaluating URLs together with ContentView controls.

* *UrlEvaluationMode*  
Use this property to specify the url evaluation mode filter - URL segments or query string. Supported options:
  * *UrlPath* - This is the default option. The url has the following structure:
http://[sitefinity]/page/-in-tags/tags/site1-tag1
  * *QueryString* - Generates the url in the following format:
http://[sitefinity]/page?taxonomy=tags&propertyName=tags&taxon=site1-tag1

* *TaxaCountLimit *  
Use this property to specify the maximum number of taxa to be displayed.
