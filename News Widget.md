Use this widget to display already created news.

**PREREQUISITES**: You have created at least one news item. For more information, see [Creating and editing news](http://docs.sitefinity.com/create-news-items).

###Content

1.Click *Edit* button in the upper-right corner of the widget. The News designer Content view appears where the text editor is displayed.

2.Choose which news of all the created news you want to display.
In **Which news to display?** radio button select one of the following:

###### All published news

All created news are displayed.

###### Selected news...

Custom selection of news items.
To select the news you want to display, click *Select* button.
A list of all news appears.
Select the one or more news items and click *Done selecting*.

###### Filtered news by...

You can narrow the displayed news, using categories, tags, and dates.

Select one or more of the following:

* Categories…

Click the *Select* button to select the categories from which you want to display news and click *Done selecting*.

* Tags…

Click *Select* button to select the tags, so that news tagged with those particular tags will be displayed and click *Done selecting*.

* Dates…

Click *Select* button.
Select one of the predefined time intervals, so that news created during that interval will be displayed or choose *Custom range…* and use the *From* and *To* input fields to select a time interval. When finished click *Done selecting*.

###List settings

On this tab you choose how to display the news you have selected.

* Use paging 

If you select Use paging radio button, the system divides the news into pages.
In the input field you specify how many news per page you want to display.

* Use limit

If you select Use limit radio button, the system displays only a limited number of the news you have chosen to display.
In the input field, you specify how many news you want to display.

* No limit and paging

If you select No limit and paging radio button, the system displays all the news that you have selected in Content tab.

* Sort news

In *Sort news* drop-down box select a sorting criterion for the news. Possible options are:

* Last published
* Last modified
* By Title (A-Z)
* By Title (Z-A)
* As set manually
* As set in Advanced mode

The first four options sorts the items respectively by *PublicationDate*, *LastModified* and *Title*.

###### As set manually

This option can be used only when *Selected news…*  option is selected from the designer’s *Content tab*. By selecting *As set manually* the selected items will be displayed as they are reordered in the *Content* tab. In case other option in the *Content* tab is selected but the selected sorting option is *As set manually*, the items are sorted by the default option: *Last published*.

###### As set in Advanced mode

If you wish to sort the items by property that is not displayed in the sort dropdown you have to add a new sorting expression in the designer’s *Advanced* mode. For example, if you want to sort news by news’ *Content* property, go to *Advanced -> Model* and add *Content ASC* for *SortExpression*. Then *As set in Advanced mode* option will be selected by default in the sort dropdown.

* List template

In List template, select the template that is used to display the news on the webpage.

* CSS classes

Applies additional Css classes to the News widget.
You do this by specifying the class names under the More options section.

###Single item settings

On this tab you choose the way to display the news.

1.Open single item in...

In *Open single item in…*, select one of the following:

* Auto-generated page

When a news item is clicked it is displayed in a page which is automatically generated and has the same layout as the list page.

* Selected existing page…

You select a page from the existing pages with certain layout where a news item will be displayed when clicked. 

**NOTE**: In order to display the news, the page you have selected must have the News widget added.

2.Detail template

You select the template which is used to display the news on the webpage.

3.CSS classes

Applies additional Css classes to the News widget.
You do this by specifying the class names under the More options section.

###Advanced settings

You can specify additional properties to the control by clicking the Advanced button in the designer.

1.DetailsPageId

Gets the Id of the page selected in the Single item settings view under Selected exsting page.. option.

2.DetailTemplateName

Gets the template chosen in the Single item settings view under Detail template dropdown,

3.DisableCanonicalUrlMetaTag

Sets a rel="canonical" meta tag to the news items. For more information, see [canonical urls](https://support.google.com/webmasters/answer/139066?hl=en).

4.ListTemplateName
Gets the template chosen in the List settings view under List template dropdown,

5.OpenInSamePage

Defines whether to open the detail view in a new window when clicling on the news item title in list view. Default value is False. 

###Model settings

Displays all the properties that are directly bound to the model of the control. You can access these properties by clicking the Model button in the Advanced view.

1.DetailCssClass

Gets/sets an additional css class to the details view.

2.DisplayMode

Gets the value selected in the Simple List settings view. Default value is *Paging*.

Other possible values are:

* Limit
* All

3.EnableSocialSharing

When set to True, enables sharing to Facebook, Google+, etc. for your content depending on the settings that you have applied in [Basic settings](http://www.sitefinity.com/documentation/documentationarticles/user-guide/basic-settings/social-sharing). Default value is False. 

4.FilterExpression

Filters news items based on additional filter expression.

5.ItemsPerPage

Defines the number of news items per page when paging is enabled. Default value is 20.

6.ListCssClass

Gets/sets an additional css class to the list view.

7.ProviderName

If you have more than one providers added, you can specify the name of the non-default provider. When left empty - the default provider is used.

8.SelectionMode

Gets the option that is chosen in the Content view Which news to display? section. Possible values:

* AllItems

* SelectedItems

* FilteredItems

9.SerializedAdditionalFilters

10.SerializedSelectedItemsIds

When news items are filteres based on Date, Tags or Categories, the ids o the selected filter criterions are serialized and populated in that field. For example:

["3f47d0b8-2d22-6e58-888c-ff0000bfc4e0"]

11.SerializedSelectedTaxonomies

12.SerializedTaxonomyFilter

13.SortExpression

Adds additional sort expression for the news items. Default value is *PublicationDate DESC*. 

