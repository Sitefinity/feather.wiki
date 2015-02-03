## Issue
You will experience the issue if you meet all of the following prerequisites in the given order:

1. You were using Feather 1.1.50.2.
2. You have the Navigation widget on one or more of your pages. 
3. You have chosen to display custom selection of pages in the widgets.
4. You have upgraded Feather to version 1.1.60.2.

As a result you will see that the Navigation widget is not displaying pages and if you open its designer, there are no selected pages under the option *Custom selection of pages...*.

## Reason
In Feather 1.1.60.2 we changed the property *SerializedSelectedPageIds* to *SerializedSelectedPages* in the class *Telerik.Sitefinity.Frontend.Navigation.Mvc.Controllers.NavigationController*. This is causing a breaking change in the database and an upgrade code should be executed.

## Solution
We have prepaired an upgrade code that will apply all needed changes to the database.

To run the code follow these steps:

1. Download [the archive](Documentation/Files/UpgradeNavigation.zip) with the upgrade code.
2. Unzip the content of the archive into your SitefinityWebApp project's directory.
3. Include the new files in the project and build it.

    **Note:** You should have a reference to the *Telerik.Sitefinity.Frontend.Navigation.dll* which is located in the *bin* folder of the project.
4. Navigate to *[your-site-url]/upgradenav.aspx*.
5. Click the *Upgrade* button.

After executing the code, all navigation widgets should start working as expected.
