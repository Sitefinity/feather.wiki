Use the *Account activation* widget when the account of the user is not immediately activated, but must first be confirmed.
You must add the *Account activation* widget on the confirmation page. The confirmation page can be the same page, where the *Registration* widget is added or another page.
  
**PREREQUISITES**: When configuring the *Registration* widget, on *Account activation* tab you must have selected *By confirmation link sent to user email* radio button. 

###Configure the *Account activation* widget

1. Drag the *Account activation* widget on the same page that you have chosen in *Registration* widget, on *Account activation* tab, after you have selected *By confirmation link sent to user email* radio button.
2. Open the *Account activation* widget designer.
3. Select the template you want to use.
4. Select the profile page. This will be the link that navigate the user to the page where the *Profile* widget is dropped (if account activation is successfull).
5. To apply additional CSS classes to the *Account activation* widget, under the *More options* section specify the CSS class names. 

###Advanced settings

To define additional advanced properties of the *Account activation* widget, in the widget designer, click *Advanced* and define the following: 

* *TemplateName*  
Reflects your selection in the *Template* dropdown menu in the *Simple view* of the widget.

To define additional model properties of the *Account activation* widget, in the widget designer, click *Advanced* and after that click *Model* and define the following: 

###Model settings

* *CssClass*  
If you specified a CSS class in the *Simple view* of the widget, the value is copied in the *Model* as well.

* *MembershipProvider*  
In *MembershipProvider* field enter the name of the membership provider for the user that you use to authenticate in Sitefinity.

* *ProfilePageId*  
In case profile page is specifically selected, the IDs of the selected profile page is populated in that field.
