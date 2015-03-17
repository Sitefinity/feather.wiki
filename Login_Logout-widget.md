Use this widget to display information of the currently logged user. The widget provides also ability to logout and login as well.
Perform the following procedure:
 -	Drag the Login / Logout button widget on the page and click the Edit button in the upper-right corner of the widget.
The widget configuration opens in advanced mode.
 -	By default the Login / Logout button  widget displays the first, the last name, user avatar image and a logout button who is currently logged in. 

![Image title](Documentation/Images/loginwidget.png)
 -	Login button and “Register now” link will be displayed if user is not login.

The Login/Logout button widget provides the following configurations:
-	Login page selector –  If you have the Login form and the Login/Logout button widgets on different pages, 

![Image title](Documentation/Images/logoutwidget.png)

you must a page, where the Login widget is dropped. This way, when an unlogged user, clicks the Log in link, the Login page is displayed.
-	Registration page selector – This is the page where you have dropped Registration widget. The page will be opened when user click “register now” link. The link is visible when user is logged out.
-	After logout users will be redirected to... selector – This is the page where user will be redirected after he logs out.
-	User profile page selector – This is the page where you have dropped Profile widget
-	Template selector – A dropdown list with predefines widget templates
-	Login with Windows Security Token Service – Learn more. (link)
-	CSS classes – Specifies a css class that will be applied to the Login/Logout button widget.

![Image title](Documentation/Images/LoginLogout.png)
 When you are finished, click Save. The Edit window closes.

You can create new widget templates for the *Login / Logout button* widget either in Sitefinity backend, or in the file system. 

Create templates in the backend:

  1. Navigate to *Design* -> *Widget Templates* -> *Create a template*. 
  2. From the dropdown menu, choose *LoginStatus(MVC)*.  
**NOTE:** The name of your template must start with *LoginStatus*.  

Once you create the new *LoginStatus* widget template, you can use it when you open the widget for editing.

Create templates in the file system:

  1. Open the project folder and navigate to **~\MVC\Views**. 
  2. Create a folder, named **LoginStatus**. 
  3. Add a new view, as a **.cshtml** file. The view must start with *LoginStatus* in its file name.

Once you create the new *LoginStatus* widget template, you can use it when you open the widget for editing.

Here is a links to the default *Login / Logout button* templates, that Feather ships with:
 - https://github.com/Sitefinity/feather-widgets/blob/master/Telerik.Sitefinity.Frontend.Identity/Mvc/Views/LoginStatus/LoginStatus.LoginButton.cshtml
 - https://github.com/Sitefinity/feather-widgets/blob/master/Telerik.Sitefinity.Frontend.Identity/Mvc/Views/LoginStatus/LoginStatus.LoginName.cshtml

