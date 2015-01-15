DynamicContent widgets in Feather provide intuitive helper methods for working with hierarchical content types. This bring forth the functionality to display parent/child items of the hierarchical content types in the widget views using simple helper methods.

### Access Child items

To access the child items of dynamic content object you can use the following helper method inside detail templates of the widget:

    @using Telerik.Sitefinity.Frontend.DynamicContent.Mvc.Helpers;

    @Model.Item.ChildItems("ChildType1")

This will return collection of ItemViewModel type therefore the properties of the child items could be accessed like this: 


    @using Telerik.Sitefinity.Frontend.DynamicContent.Mvc.Helpers

    <ul class="list-unstyled">
        @foreach (var item in Model.Item.ChildItems("ChildType1"))
        {
            <li>
                <h3>
                    @item.Fields.Title
                </h3>
            </li>
        }
    </ul>

### Access Parent item

To access the parent item of dynamic content object you can use the following helper method inside detail templates of the widget:

    @using Telerik.Sitefinity.Frontend.DynamicContent.Mvc.Helpers;

    @Model.Item.ParentItem()
