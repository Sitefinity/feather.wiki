Use the _Comments_ widget to give the users the possibility to leave a comment on a page.

**PREREQUISITES**: You must have enabled comments for pages. For more information, see [Administration: Enable comments and ratings](http://docs.sitefinity.com/administration-enable-comments-and-ratings).

Drop the widget anywhere on the page that you want users to be able to leave and read comments. You can then see the comment in the comments module. For more information, see [Comments module](http://docs.sitefinity.com/overview-comments-module).

The Comments widget can be congigured differently than the comments that a user can leave for an individual item, such as news. You can switch on and off comment for different items in the respective item’s module. For example, you can to switch on and off comments for news when you create or edit the news.
The _Comments_ widget's look and functioanlity depend on the configuration made from the addministration settings. The widget support different behaviour depending on the following configurations:
You can configure the following:
AllowComments
Requires authentication
Requires approval
Enable email subscription

Fore more details on this settings see [Commentable types settings](http://docs.sitefinity.com/administration-enable-comments-and-ratings)

You can also configure the paging size and sorting options for all comments widget from Sitefinity backednd-> Administration->Settings->Addvanced->CommentsModule

To edit options for a single _Comments_ widget, click _Edit_ button in the upper-right corner of the widget. In the Comments window that appears, configure the following:

###Basic settings

* *Template*  
Select the template you want to use for the _Comments_ widget on the webpage.

* *CSS classes*  
Expand *More options* section to specify additional CSS classes to the widget.

###Advanced settings

In *Advanced* settings, you specify individual properties of the widget:

* *Template*  
Gets and sets the template used for _Comments_ widget.

####Model settings

Model settings display all properties directly bound to the *Comments* widget model. Access these properties by clicking the *Model* button in *Advanced* settings.

* *CommentsAutoRefresh*  
Gets and sets whether the comments should aways authorefresh in order to keep end user updated with the latest comments posted for the item while reviewing the page.

* *CommentsRefreshInterval*  
Gets and sets interval in milliseconds how often comments list should be autorefreshed. This setting will be used only if *CommentsAuthoRefresh* is set to *true*.

* *CommentTextMaxLength*  
Gets and sets the max length of the comment message that will be displayed at once when load comments list. End user will be able to read the full message clicking *Read full comment* link.

* *CssClass*  
Gets and sets the CSS class applied to the _Comments_ widget template upper element.

* *DataSource*  
Gets and sets the provider used for a comments source. Leave this field as it is in order to leave the _Comments_ widget linked to the current Sitefinity page.

* *GroupKey*  
Gets and sets the [group](http://docs.sitefinity.com/for-developers-work-with-groups) used for asociating comments. Leave this field as it is in order to leave the _Comments_ widget linked to the current Sitefinity page.

* *ThreadIsClosed*  
Gets and sets wether the paricular widget will allow posting of comments or will just list them. The default value is *False* and submitting of comments are allowed.

* *ThreadKey*  
Gets and sets the [thread key](http://docs.sitefinity.com/for-developers-work-with-threads) of the thread used for a comments source. Leave this field as it is in order to leave the _Comments_ widget linked to the current Sitefinity page.

* *ThreadTitle*  
Gets and sets the title of the thread used for a comments source. Leave this field as it is in order to leave the _Comments_ widget linked to the current Sitefinity page.

* *ThreadType*  
Gets and sets the type of the thread used for a comments source. Leave this field as it is in order to leave the _Comments_ widget linked to the current Sitefinity page.
