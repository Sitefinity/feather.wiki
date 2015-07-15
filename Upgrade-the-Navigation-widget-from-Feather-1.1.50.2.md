This article guides you through resolving potential issues when upgrading the _Navigation_ widget of your _Feather_ project to version **1.1.60.2**. 

### Issue
You may experience problems when upgrading the _Navigation_ widget if you meet the following conditions:

1. You are using _Feather_ version **1.1.50.2**.
2. You are using the _Navigation_ widget on one or more pages. 
3. You chose to display _Custom selection of pages..._ in the _Navigation_ widget.
4. You have upgraded _Feather_ to version **1.1.60.2**.

As a result, the _Navigation_ widget is not displaying pages. In addition, when opening the designer, there are no selected pages under the option *Custom selection of pages...*.

### Reason
In _Feather_ version **1.1.60.2**, in the *Telerik.Sitefinity.Frontend.Navigation.Mvc.Controllers.NavigationController* class, the *SerializedSelectedPageIds* property is changed to *SerializedSelectedPages*.  This causes a breaking change in the database. 


### Solution
To resolve the issue, you need to apply all required changes to the database by executing an upgrade code. Follow this procedure:

1. Download the [UpgradeNavigation.zip](Documentation/Files/UpgradeNavigation.zip) file.
2. Unzip the content of the archive into your project's **SitefinityWebApp** directory.
3. Include the new files in the project and build it.  
    **NOTE:** You must have a reference to the **Telerik.Sitefinity.Frontend.Navigation.dll**, located in the **bin** folder of the project.
4. Navigate to **[your-site-URL address]/upgradenav.aspx**.
5. Click the *Upgrade* button.

As a result, after executing the upgrade code, all navigation widgets work properly without any issues.