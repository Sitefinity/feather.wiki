This tutorial demonstrates how to add a feed selector in a designer's view. For more information on feeds, see [Publishing system: Feeds](http://docs.sitefinity.com/publishing-system-feeds). For more information on selectors in MVC, see principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

![Image title](Documentation/Images/feedSelector.JPG)

###  Prerequisites
You have created at least one feed. For more information, see [Create feeds](http://docs.sitefinity.com/create-feeds).

### Adding a feed selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "components" : ["sf-feed-selector"]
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
<sf-list-selector sf-feed-selector sf-selected-item="selectedItem" sf-selected-item-id="selectedId"></sf-list-selector>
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