## Issue
You will experience the issue if you meet the following prerequisites:

1. You were using Feather 1.1.50.2.
2. You have the Navigation widget on one or more of your pages and you have chosen to display custom selection of pages in the widget.
3. You have upgraded Feather to version 1.1.60.2.

As a result you will see that the Navigation widget is not displaying pages and if you open its designer, there are no selected pages under the option *Custom selection of pages...*.

## Reason
In Feather 1.1.60.2 we changed the property *SerializedSelectedPageIds* to *SerializedSelectedPages* in the class *Telerik.Sitefinity.Frontend.Navigation.Mvc.Controllers.NavigationController*. This is causing a breaking change in the database and an upgrade code should be executed.

## Solution
We have prepaired an upgrade code that will apply all needed changes in the database. After executing the code, all navigation widgets should work as expected.

To run the code follow these steps: