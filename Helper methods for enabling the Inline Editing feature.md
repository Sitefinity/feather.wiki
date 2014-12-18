MVC widgets in Feather support [Inline Editing feature] ( http://www.sitefinity.com/documentation/documentationarticles/user-guide/website-content/creating-and-editing-content-while-browsing-the-website ) of Sitefinity.

The widgets in Feather-widgets repository support the Inline Editing feature by default.
This feature can be enabled for the custom widgets as well following [this documentation](http://www.sitefinity.com/documentation/documentationarticles/how-to-enable-inline-editing-for-your-custom-module ).

In addition to the default functionality, Feather allows you to enable the Inline Editing using the _InlineEditingAttributes_ and _InlineEditingFieldAttributes_ helpers. This way Feather will generate automatically for you the required attributes so you can have a cleaner markup. 

To enable Inline Editing in Feather views try the following steps:

1.	Add _InlineEditingAttributes_ to your view- provide to this methods providerName, type and id of the item that will be editable:

   ```CSharp

    <li @Html.InlineEditingAttributes(Model.ProviderName, "Telerik.Sitefinity.News.Model.NewsItem", item.Id)>
    </li>

   ```

2.	Add the _InlineEditingFieldAttributes_ helper to the html element to enable the editing of particular field. When _InlineEditingFieldAttributes_ are presented to any html element, whole inner text content will be editable:

    ```CSharp

<a @Html.InlineEditingFieldAttributes("Title", "ShortText") href="…">@item.Title</a>

    ```

    The _InlineEditingFieldAttributes_ receive as parameters:

    _propertyName_ – the name of the property that will be edited

    _fieldType_ – refers to the type of field used while editing. For example “ShortText”,  “LongText”, “DateTime”, “FlatTaxon”, “HierarchicalTaxon”, “ImageField”, “ChoicesCheckBoxes”, “ChoicesRadioButtons”, “ChoicesDropDown”, “YesNo”.