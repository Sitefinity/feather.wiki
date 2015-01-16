If you have created and activated a dynamic module, the system automatically creates a widget and displays the widget in the content widget group. You use the widget to select which of your dynamic content to display on the website and to choose how to display the content.

**PREREQUISITES**: You have created at least one dynamic content type. For more information, see [Dynamic modules](http://docs.sitefinity.com/overview-dynamic-modules-and-the-module-builder).

After you have dragged the widget on your page you must configure it to display content types. The following tutorial assumes you have dynamic content type with name Countries.

###Content view

1.Click *Edit* button in the upper-right corner of the widget.

2.Choose which dynamic items you want to display. In *Which countries to display?* radio button select one of the following:

* All published countries

All created items are displayed.

* Selected countries

Custom selection of dynamic content items. To select the countries you want to display, click *Select* button. A list of all countries appears. Select the one or more countries and click *Done selecting*.

* Narrow selection by...

You can narrow the displayed countries using dates.

**Dates…

Click *Select* button. 

Select one of the predefined time intervals, so that news created during that interval will be displayed or choose *Custom range…* and use the *From* and *To* input fields to select a time interval. When finished click *Done selecting*.

###List settings

On this tab you choose how to display the news you have selected.

* Use paging 

If you select Use paging radio button, the system divides the countries into pages.
In the input field you specify how many countries per page you want to display.

* Use limit

If you select Use limit radio button, the system displays only a limited number of the countries you have chosen to display.
In the input field, you specify how many countries you want to display.

* No limit and paging

If you select *No limit and paging* radio button, the system displays all the countries that you have selected in the Content view.

* Sort countries

In *Sort countries* drop-down box select a sorting criterion for the countries. Possible options are:

* Last published
* Last modified
* By Title (A-Z)
* By Title (Z-A)
* As set manually
* As set in Advanced mode

The first four options sorts the items respectively by *PublicationDate*, *LastModified* and *Title*.

###### As set manually

This option can be used only when *Selected countries…*  option is selected from the designer’s *Content tab*. By selecting *As set manually* the selected items will be displayed as they are reordered in the *Content* tab. In case other option in the *Content* tab is selected but the selected sorting option is *As set manually*, the items are sorted by the default option: *Last published*.

###### As set in Advanced mode

If you wish to sort the items by property that is not displayed in the sort dropdown you have to add a new sorting expression in the designer’s *Advanced* mode. For example, if you want to sort news by news’ *Content* property, go to *Advanced -> Model* and add *Content ASC* for *SortExpression*. Then *As set in Advanced mode* option will be selected by default in the sort dropdown.

* List template

In List template, select the template that is used to display the news on the webpage.

* CSS classes

Applies additional Css classes to the Dynamic content widget.
You do this by specifying the class names under the More options section.

###Single item settings

On this tab you choose the way to display the dynamic content items.

1.Open single item in...

In *Open single item in…*, select one of the following:

* Auto-generated page

When a dynamic content item is clicked it is displayed in a page which is automatically generated and has the same layout as the list page.

* Selected existing page…

You select a page from the existing pages with certain layout where a dynamic content item will be displayed when clicked. 

**NOTE**: In order to display the dynamic content items, the page you have selected must have the Dynamic content widget added.

2.Detail template

You select the template which is used to display the dynamic content items on the webpage.

3.CSS classes

Applies additional Css classes to the Dynamic content widget.
You do this by specifying the class names under the More options section.

###Advanced settings

You can specify additional properties to the control by clicking the Advanced button in the designer.

1.DetailsPageId

Gets the Id of the page selected in the Single item settings view under *Selected existing page...* option.

2.DetailTemplateName

Gets the template chosen in the Single item settings view under Detail template drop-down.

3.ListTemplateName

Gets the template chosen in the List settings view under List template drop-down,

4.OpenInSamePage

Defines whether to open the detail view in a new window when clicking on the dynamic content item title in list view. Default value is *False*. 

###Model settings

Displays all the properties that are directly bound to the model of the control. You can access these properties by clicking the Model button in the Advanced view.

1.CurrentlyOpenParentType

2.DetailCssClass

Gets/sets an additional CSS class to the details view.

3.DisableCanonicalUrlMetaTag

Sets a rel="canonical" meta tag to the news items. For more information, see [canonical urls](https://support.google.com/webmasters/answer/139066?hl=en).

4.DisplayMode

Gets the value selected in the Simple List settings view. Default value is *Paging*.

Other possible values are:

* Limit
* All

5.EnableSocialSharing

When set to True, enables sharing to Facebook, Google+, etc. for your content. Default value is False. Default value is False. 

6.FilterExpression

Filters news items based on additional filter expression.

7.ItemsPerPage

Defines the number of news items per page when paging is enabled. Default value is 20.

8.ListCssClass

Gets/sets an additional css class to the list view.

9.ListMode



10.ParentFilterMode



11.ProviderName

If you have more than one providers added, you can specify the name of the non-default provider. When left empty - the default provider is used.

12.RelatedFieldName

Gets the option that is chosen in the Content view Which news to display? section. Possible values:

* AllItems

* SelectedItems

* FilteredItems

13.RelatedItemProviderName

The name of the provider that the related data uses.

14.RelatedItemType

When news items are filteres based on Date, Tags or Categories, the ids o the selected filter criterions are serialized and populated in that field. For example:

["3f47d0b8-2d22-6e58-888c-ff0000bfc4e0"]

15.RelationTypeToDisplay

The relation type specifies whether related items are children or parents of the source item.

16.SelectionMode


17.SerializedAdditionalFilters

Adds additional sort expression for the news items. Default value is *PublicationDate DESC*.

18.SerializedSelectedItemsIds

19.SerializedSelectedParentsIds

20.ShowListViewOnEmptyParentFilter

21.SortExpression

Default value is Title DESC.