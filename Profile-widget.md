Use the _Profile_ widget to preview and edit user profile details. It can be used for the current user or any other user depending on the widget configuration.

###Configure edit mode

1. Open the _Profile_ widget designer.
1. Select "Edit mode only" (it is the default option).
1. Choose a behavior for when the changes are saved.

    - "Show a message above form" will render a simple message above the form to notify the user that the changes are applied.

    - "Open a specially prepared page..." allows you to select a page from Sitefinity that the user will be redirected to after saving the profile.

1. Choose a template.

    - There is one template out of the box - _ProfileEdit_. Any view template that exists in _~/Mvc/Views/Profile_ and starts with _Edit._ will be available in the drop down.

###Configure read mode

1. Open the _Profile_ widget designer.
1. Select "Read mode only".
1. Choose a template.

    - There is one template out of the box - _ProfilePreview_. Any view template that exists in _~/Mvc/Views/Profile_ and starts with _Read._ will be available in the drop down.

###Configure both modes

_Users will see the profile in preview with the option to edit it._

1. Open the _Profile_ widget designer.
1. Choose a behavior for when the changes are saved.

    - "Switch to 'Read mode'" will return the user to read mode where the changes are applied.

    - "Show a message above form" will render a simple message above the form to notify the user that the changes are applied.

    - "Open a specially prepared page..." allows you to select a page from Sitefinity that the user will be redirected to after saving the profile.

1. Choose a preview template.

    - There is one read template out of the box - _ProfilePreview_. Any view template that exists in _~/Mvc/Views/Profile_ and starts with _Read._ will be available in the drop down.

1. Choose an edit template.

    - There is one edit template out of the box - _ProfileEdit_. Any view template that exists in _~/Mvc/Views/Profile_ and starts with _Edit._ will be available in the drop down.

###Advanced configuration

1. Set up _Profile_ widget to display the profile of a specific user:

    - Fill out the _UserName_ field with the user name of the user;
    - Modify _MembershipProvider_ if the user is from a non-default membership provider;

1. The _ProfileBindings_ property:

```json
   [
      {
         ProfileType: "Telerik.Sitefinity.Security.Model.SitefinityProfile",
         Properties: [
            { Name: "FirstName", FieldName: "FirstName", Required: true },
            { Name: "LastName", FieldName: "LastName", Required: true }, 
            { Name: "About", FieldName: "About" } 
         ]
      }
   ]
```

   This property specifies how profile properties are bound to the form. If you have a custom field for profiles that you want to be editable you can add it in the Properties collection just like the default fields. The model of the profile widget will have a _Profile_ dictionary containing the properties that were mapped in the _ProfileBindings_.

```cshtml
   @Html.TextBoxFor(u => u.Profile["FirstName"])
```