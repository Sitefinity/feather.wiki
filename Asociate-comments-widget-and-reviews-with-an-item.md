You can manage the comments and Reviews in your website with the built-in _Comments_ and _Reviews_ widgets. These widget can be used for leaving a comment on page or can be asociated with particular item, for example news, blog, etc. 

Feather provides few helper methods for asociating _Comments_ and _Reviews_ widgets with your item.

### Asociate _Comments_ and _Ratings_ with IDataItem. 
In case you want to add _Comments_ or _Reviews_ and asociate it with IDataItem like blogs you can use the following helper methods:

````
@using Telerik.Sitefinity.Frontend.Mvc.Helpers;

@Html.CommentsCount(navigateUrl, @Model.Item.DataItem)
````

where *navigateUrl* is url where the "Leave comment", "Write rating" and the count symbol will redirect.
and @Model.Item.DataItem is an instance to the IDataItem to which you asociate comments.

````
@using Telerik.Sitefinity.Frontend.Mvc.Helpers;

@Html.CommentsList(@Model.Item.DataItem)
````