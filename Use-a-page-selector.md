This tutorial demonstrates how to add a page selector in a MVC widget designer's view. For more information, see [Pages](http://www.sitefinity.com/documentation/documentationarticles/user-guide/pages) in Sitefinity. For more detailed information on selectors in MVC Feather, see the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

![Image title](Documentation/Images/pageSelector.JPG)

### Adding a page selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "components" : ["sf-page-selector"]
}
    ```
2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller (note that the designerview-_yourview_.js should be place inside the _~/Mvc/Scripts/[WidgetName]_ folder):

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-list-selector sf-page-selector sf-selected-item="selectedItem" sf-selected-item-id="selectedId" />
    ```

You can use the attributes **sf-selected-item** and **sf-selected-item-id** to access the selected value. If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).

The values of the attributes are scope properties that you must have added in your widgets controller:

 <pre lang="c#"><code>
public string SelectedItem
{
    get;
    set;
}

public string SelectedItemId
{
    get;
    set;
}
</code></pre>