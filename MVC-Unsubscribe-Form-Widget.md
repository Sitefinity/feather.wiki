Use this widget to display subscribers of an email campaign a link for unsubscribing from the email campaign or from both the campaign and the mailing list they belong to.

PREREQUISITES: You have created at least one mailing list to which visitors can subscribe and unsubscribe. For more information, see [Create mailing lists](http://docs.sitefinity.com/create-mailing-lists).

After you have dragged the *Unsubscribe form* widget on your page you must configure it to display the unsubscription form.

1. To do this, click *Edit* button in the upper-right corner of the widget.  
    The _Unsubscribe_ window appears.
2. Select _Unsubscribe by_ option:
  * Link (included in newsletter)  
![Image title](Documentation/Images/unsunscribeLinkOption.jpg)
     1. In the text editor, enter the text displayed when a user unsubscribes from an email campaign.
     2. Use _Insert dynamic data_ in the text dropdown box to insert different placeholders in your email campaign, such as the name and the email of the subscriber or different properties of the mailing list.  
   For example, your message can start like this _Dear {|Subscriber.FirstName|}, you have successfully unsubscribed from our monthly newsletter_. The message can appear like this: _Dear John, you have successfully unsubscribed from our monthly newsletter_.
  * Email address   
![Image title](Documentation/Images/unsubscribeEmailOption.jpg)
     1. Select the mailing list from which the user will be unsubsribed by clicking *Select* button.  
    From the list of mailing lists that appears, select one mailing list and click *Done selecting*.
     2. Select option for *When the form is successfully submitted...*:   
   *Show message* is selected option by default. If you would like to open another page after successful subscription, then select *Open a specially prepared page...*. Use *Select* button to open the page selector and select a page.     
3. In *Template* section, select the template you want to use.  
   All *Unsubscribe form* widget templates created from the backend and in file system are listed in *Template* dropdown.      
4. Expand More options section to specify CSS file names and apply additional CSS classes to the Subscribe form widget.  
5. When you are finished with all the settings, click _Save_.    
   The _Unsubscribe form_ window closes and the widget is configured to display the form.  
6. In the mail menu, click _Marketing » Mailing lists_.  
7. Click the _Actions_ menu of the mailing list where you want to display an unsubscribe link.
8. In the dropdown, click _Properties_ and expand _Mail settings_.
9. Under _Unsubscribe page_, click _Select a page_.
10. Select the page where you have dropped the _Unsubscribe form_ widget and click _Done_.
11. Save your changes.
12. Open the text of the campaign issue where you want to display the unsubscribe link.  
  To do this, click _Marketing » Campaigns » < Campaign name > » < Issue name >_.
13. In the text of the issue, enter _{|MergeContextItems.UnsubscribeLink|}_ where you want to display the link.
14. Save your changes.

If you've selected _Link(included in newsletter)_ option, when a user receives the issue and clicks the link, the system will automatically unsubscribe the user from the campaign and will display the message created in Step 2. If you've selected _Email address_, the user can be unsubscribed from the mailing list by email address.

###Model settings

Model settings display all properties directly bound to the *Unsubscribe form* widget model. Access these properties by clicking the *Model* button in *Advanced* settings.

* *WidgetTitle*  
Gets or sets the title of the widget displayed in the tempalte when EmailAddress unsubscribe mode is selected.

* *WidgetDescription*  
Gets or sets the description of the widget displayed in the tempalte when EmailAddress unsubscribe mode is selected.