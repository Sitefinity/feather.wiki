Similar to filtering the related data items for standart widgets, Dynamic MVC widgets also support filtering by related data items. The following tutorial will provide you a step-by-step instructions to filter the Dynamic Content items by Related data items via the URL.

**Prerequisites:** Make sure that you have added Related data of type News to the Cities dynamic content type and name the field "CityGuide". See the image below:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/CityGuideRelatedData.JPG)

1.Create new page with name RelatedData that uses the Bootstrap.default template.

2.Drag & drop the MVC News widget on the page.

2.Drag & drop the Cities MVC widget on the page.

3.Click the Edit button of the Cities MVC widget to open the widget designer.

4.Click the Advanced button and click Model.

5.Set the related data properties:

**RelatedFieldName** - the name of the related data field. 
In this tutorial you must set it to **CityGuide**.

**RelatedItemType** - the full type name of the related data field. 
In this tutorial you must set it to **Telerik.Sitefinity.News.Model.NewsItem**.

**RelationTypeToDisplay** - the relation type specifies whether related items are children or parents of the source item. 
In this tutorial you must set it to **Parent**.

**RelatedItemProviderName** - the name of the provider that the related data uses. 
In this tutorial this field must be left empty.

6.Click Save.

7.Publish the page and view it on the frontend.

By default you will see all cities and all news items on the page.

8.Click on a specific city name. For example if you click on Plovdiv the url will be similar to the one below:

http://domain:xxxx/relateddata/bulgaria/plovdiv

As a result you will be navigated to the detail view of the city and news items will be filtered so that only those which are related to the city are displayed. See image below for example:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/relatedNews.JPG)