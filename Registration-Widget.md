Use this widget to provide the users of your website with the opportunity to register.

## Configure the Registration widget

After you place the *Registration* widget on your page, perform the following: 

1. Click _Edit_ button in the upper-right corner of the widget. The _Registration_ window appears.
2. On this tab, perform the following:
    1. In Providers dropdown, select provider, where the user will be registered 
    2. In Roles, which the user will be assigned to… choose whether the user is assigned to any roles.
       1. Click Select button, select the roles to which you want to assign the user and click Done selecting.
       For more information about roles, see [Overview: Roles](http://docs.sitefinity.com/overview-roles).
    4. In When the form is successfully submitted... choose what to display after the registration form have  been completed by the user.
Select one of the following radio buttons:
       * **_Show a message_**
         1. The message that will displayed when form is submitted is "Thank you! You are successfully registered." 
       * **_Open a specially prepared page..._**
         1. Click Select a page button, from the tree select the page that opens when registration is complete, and click Done selecting.
    5. Under Login page, select the page that opens when the user clicks "Back to Login" link.
The page must have Login form widget (https://github.com/Sitefinity/feather-docs/wiki/Login-Form-Widget) added to it.
    6. In Registration form template dropdown, choose the template for the registration form.
    7. In More options section, for CSS class input field, you can choose a class name for the Registration widget if later you want to set a CSS style for this particular widget.

3. In the Account activation tab page, you choose when to activate the account of the user who completed the registration form. Select one of the following radio buttons:
  * **_Immediately_**
     1. The account is activated when the user clicks Register button in the registration form.
If, after the user account has been activated, you want to send a confirmation email, select Send an email for successful registration checkbox.
In 'Success' email template, select the template for the email that the system sends to the user when the account has been successfully activated.
  * **_After a confirmation_**
    1.  Under Confirmation page, select the page that opens when the user clicks the confirmation link in the email.
The page must have the [Account activation widget](https://github.com/Sitefinity/feather-docs/wiki/Account-Activation-Widget) added to it.
     2.  Click Select a page… button, select the page from the tree, and click Done selecting.
     3.  Select a template for the email that the system sends to the user for account confirmation.

When you are finished with all the settings, click Save.
The Registration window closes and the Registration widget is configured to display the users you have selected.
For more information about advanced configuration options, see [Advanced configuration of widgets](http://docs.sitefinity.com/advanced-configuration-of-widgets).

## Create new widget templates
You can create a custom template for  Registration form.
### From the backend
To create a new widget template for the _Registration_ widget in the backend:
1. Navigate to  
_Design -> Widget Templates -> Create a template_. 
2. From the dropdown menu, choose *Registration (MVC)*. 

    **NOTE:** The name of your template must start with *Registration.*. 

Once you create the new template, you can use it when you open the _Registration_ widget for editing.

### In the file system
You can also create a new widget template by adding it directly into the file system:
1. Navigate to the project folder -> *~\MVC\Views*. 
2. Create a *Registration* folder.
3. Add a new view as a **.cshtml** file with "Registration" in its name. 
Once you create the new template, you can use it when you open the _Registration_ widget for editing.
