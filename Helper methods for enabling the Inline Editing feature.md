MVC widgets in Feather support [Inline Editing feature] ( http://www.sitefinity.com/documentation/documentationarticles/user-guide/website-content/creating-and-editing-content-while-browsing-the-website ) of Sitefinity.

The widgets in Feather-widgets repository support the Inline Editing feature by default.
This feature can be enabled for the custom widgets as well following [this documentation](http://www.sitefinity.com/documentation/documentationarticles/how-to-enable-inline-editing-for-your-custom-module ).

In addition to the default functionality, Feather allows you to enable the Inline Editing using the InlineEditingRegion helper. This way Feather will generate automatically for you the required attributes so you can have a cleaner markup. 

To enable Inline Editing in Feather views try the following steps:

1.	Add _InlineEditingRegion_ to your view- provide to this methods providerName, type and id of the item that will be editable:

   ```CSharp

    using (Html.InlineEditingRegion(Model.ProviderName, "Telerik.Sitefinity.News.Model.NewsItem", item.Id))
    {
    }

   ```

2.	Add the following helper inside the region to enable the editing of particular text field:
    ```CSharp

    @Html.TextField(propertyName, propertyValue, fieldType)

    ```

    Where 

    propertyName – is the name of the property that will be edited

    propertyValue – the current value of the property that will be edited

    fieldType – refers to the type of field used while editing. For example “ShortText” or “LongText”



