You can show related data in the news widget following these steps:

## Add related news data to the news items:

1. Go to the backend of Sitefinity and navigate to the Content->News
2. Add custom field named “_RelatedNews_” and set its type to “_Related data_” and its Data type to “_News_”
3. Create a couple of news and set the “_RelatedNews_” field of any of the news to custom selection of the rest.

## Display the related news:

1. Create new template for the Detail view - Create file _Detail.DetailPageRelatedData.cshtml_ inside _SitefinityWebApp/Mvc/Views/News_ and copy into it the content of _Detail.DetailPage.cshtml_ . 
For more details about creating new MVC widget template check [this article](https://github.com/Sitefinity/feather/wiki/Change-MVC-widget-templates)
2. Add the following code at the bottom of the _Detail.DetailPageRelatedData.cshtml_

```HTML
@using Telerik.Sitefinity.RelatedData

<div class="sfMultiRelatedItmsWrp">
    <h2 class="sfrelatedItmTitle">Related news</h2>
    <ul class="sfrelatedList sflist">
       	@foreach (var relatedItem in Model.DetailNews.GetRelatedItems<Telerik.Sitefinity.News.Model.NewsItem>("RelatedNews"))
        {
            <li class="sfrelatedListItem sflistitem">
                @Html.ActionLink(relatedItem.Title, relatedItem.ItemDefaultUrl)    
            </li>
        }
    </ul>
</div>
```

_instead of **RelatedNews** add the name of your related data field._