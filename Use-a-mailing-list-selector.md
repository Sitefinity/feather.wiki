This tutorial demonstrates how to add a mailing list selector in a designer's view. For more information on Mailing lists in Sitefinity, see [Mailing lists](http://docs.sitefinity.com/mailing-lists). For more information on selectors in MVC, see principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

![Image title](Documentation/Images/mailingListSelector.JPG)

###  Prerequisites
You must have at least one mailing list created in order to use the selector. For more information, see [Create mailing lists](http://docs.sitefinity.com/create-mailing-lists).

### Adding a mailing list selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "components" : ["sf-mailing-list-selector"]
}
    ```

**NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-list-selector sf-mailing-list-selector sf-selected-item="selectedItem" sf-selected-item-id="selectedId"></sf-list-selector>
    ```

You can use the attributes **sf-selected-item** and **sf-selected-item-id** to access the selected value. The values of the attributes are scope properties that you must have added in your widgets controller:

 <pre lang="c#"><code>
public object SelectedItem
        {
            get;
            set;
        }

public string SelectedId
        {
            get;
            set;
        }
</code></pre>

If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).