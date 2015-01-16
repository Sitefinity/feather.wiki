DynamicContent widgets in Feather provide you with intuitive helper methods for working with hierarchical content types. Using these simple helper methods, you can display the parent and child items of the hierarchical content types in the widget views.

### Access Child items

To access the child items of dynamic content object, you use the following helper method inside the detail templates of the widget:

    @using Telerik.Sitefinity.Frontend.DynamicContent.Mvc.Helpers;

    @Model.Item.ChildItems("ChildType1")

This method returns a collection of the **ItemViewModel** type. As a result, you can access the properties of the child items using the following code: 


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

### Access Parent items

To access the parent item of dynamic content object, you use the following helper method inside the detail templates of the widget:

    @using Telerik.Sitefinity.Frontend.DynamicContent.Mvc.Helpers;

    @Model.Item.ParentItem()
