The purpose of the following article is to assist you in resolving a potential issue when upgrading your _Feather_ project to version **1.1.60.2**

## Issue
You may experience the issue if you meet the following prerequisites:

1. You were using _Feather_ with version **1.1.50.2**.
2. You have the _Navigation widget_ on one or more of your pages. 
3. You have chosen to display _Custom selection of pages..._ in the _Navigation widget_.
4. You have upgraded _Feather_ to version **1.1.60.2**.

As a result the _Navigation widget_ is not displaying pages. In addition, when opening the designer, there are no selected pages under the option *Custom selection of pages...*.

## Reason
In **Feather 1.1.60.2** the property *SerializedSelectedPageIds* is changed to *SerializedSelectedPages* in the *Telerik.Sitefinity.Frontend.Navigation.Mvc.Controllers.NavigationController* class. This causes a breaking change in the database. An upgrade code should to be executed in order to apply all needed changes to the database.

## Solution
In order to resolve the issue you need to perform the following steps:

1. Download [UpgradeNavigation.zip](Documentation/Files/UpgradeNavigation.zip).
2. Unzip the content of the archive into your _SitefinityWebApp_ project's directory.
3. Include the new files in the project and build it.  
    **Note:** You should have a reference to the *Telerik.Sitefinity.Frontend.Navigation.dll* which is located in the *bin* folder of the project.
4. Navigate to *[your-site-url]/upgradenav.aspx*.
5. Click the *Upgrade* button.

After executing the upgrade code, the issue is resolved and all navigation widgets work as expected.