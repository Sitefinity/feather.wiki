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
The page must have Login form widget (http://docs.sitefinity.com/login-widget) added to it.
    6. In Registration form template dropdown, choose the template for the registration form.
You can create a custom template by clicking Create New Template. You can edit existing templates by selecting them and clicking Edit template.
For more information, see [Create and edit widget templates](http://docs.sitefinity.com/create-and-edit-widget-templates).
    7. In More options section, for CSS class input field, you can choose a class name for the Registration widget if later you want to set a CSS style for this particular widget.

3. In the Account activation tab page, you choose when to activate the account of the user who completed the registration form. Select one of the following radio buttons:
  * **_Immediately_**
     1. The account is activated when the user clicks Register button in the registration form.
If, after the user account has been activated, you want to send a confirmation email, select Send an email for successful registration checkbox.
In 'Success' email template, select the template for the email that the system sends to the user when the account has been successfully activated.
     2. You can create a custom template by clicking Create New Template. You can edit existing templates by selecting them and clicking Edit template.
For more information, see [Create and edit widget templates](http://docs.sitefinity.com/create-and-edit-widget-templates).
  * **_After a confirmation_**
    1.  Under Confirmation page, select the page that opens when the user clicks the confirmation link in the email.
The page must have the [Account activation widget](http://docs.sitefinity.com/account-activation-widget) added to it.
     2.  Click Select a page… button, select the page from the tree, and click Done selecting.
     3.  Select a template for the email that the system sends to the user for account confirmation.
You can create a custom template by clicking Create New Template. You can edit existing templates by selecting them and clicking Edit template.
For more information, see [Create and edit widget templates](http://docs.sitefinity.com/create-and-edit-widget-templates).

When you are finished with all the settings, click Save.
The Registration window closes and the Registration widget is configured to display the users you have selected.
For more information about advanced configuration options, see [Advanced configuration of widgets](http://docs.sitefinity.com/advanced-configuration-of-widgets).