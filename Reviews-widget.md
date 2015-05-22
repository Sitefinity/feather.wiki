Use the _Reviews_ widget to give the users the possibility to write a review on a page.

![Reviews widget](Documentation/Images/reviewsWidget.JPG)

**PREREQUISITES**: You must set AllowComment to True for pages. For more information, see [Administration: Enable comments and ratings](http://docs.sitefinity.com/administration-enable-comments-and-ratings). Please note that the _Reviews_ widget doesn't depend on the setting *Enable user ratings as part of the comments*. This allow you to have comments and reviews at the same time. 

The setting *Enable user ratings as part of the comments* will be taken under consideration in order to determine whether the show by default comment or reviews by default for content item (like news).

The _Reviews_ widget has the same settings as [_Comments_](../wiki/Comments-widget). The main difference between them is that a user can add only one review per item.

Furthermore the _Reviews_ widget can be configured differently than the reviews that a user leave for an individual item, such as news. You can switch on and off reviews for different item types in the respective item’s module. 
For more information, see [Comments module](http://docs.sitefinity.com/overview-comments-module).

The _Reviews_ widget's look and functionality depend on the configuration made from the administration settings. The widget support different behavior depending on the following configurations:

* AllowComments
* Requires authentication
* Requires approval
* Enable email subscription

For more details on this settings see [Commentable types settings](http://docs.sitefinity.com/administration-enable-comments-and-ratings)

You can also configure paging size, sorting options and whether to display spam protection image for all reviews widgets from Sitefinity backend-> Administration->Settings->Advanced->CommentsModule.
