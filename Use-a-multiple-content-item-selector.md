The following article explains the basic principles of using a multiple items selector in MVC for different items as dynamic items, news items, pages, taxonomies etc..

To use the selector in multiple-selection mode, add the following path to the scripts array in your **DesignerView.*YourView*.json** file:

```js
"client-components/selectors/common/sf-selected-items-view.js",
```

Then add the attribute **sf-multiselect="true"** as shown in the code below for the page selector:

 ```html
<sf-list-selector sf-page-selector sf-multiselect="true" sf-sortable="true" sf-selected-ids="ids" sf-selected-items="slectedItems"></sf-list-selector>
    ```
    
You have to use the **sf-selected-ids** and **sf-selected-items** attributes to access the arrays of pages and their ids. Again as in the single-selection mode you must have scope properties added in your widget's controller as shown below:

 <pre lang="c#"><code>
public string SelectedItems
{
    get;
    set;
}

public string SelectedIds
{
    get;
    set;
}
</code></pre>

Then add the following code in the designer's controller:

 <pre lang="javascript"><code>
$scope.$watch('properties.SelectedItems.PropertyValue', function (newValue, oldValue) {
    if (newValue) {
        $scope.selectedItems = JSON.parse(newValue);
    }
});

$scope.$watch('selectedItems', function (newValue, oldValue) {
    if (newValue) {
        $scope.properties.SelectedItems.PropertyValue = JSON.stringify(newValue);
    }
});

$scope.$watch('properties.SelectedIds.PropertyValue', function (newValue, oldValue) {
    if (newValue) {
        $scope.ids = JSON.parse(newValue);
    }
});

$scope.$watch('ids', function (newValue, oldValue) {
    if (newValue) {
        $scope.properties.SelectedIds.PropertyValue = JSON.stringify(newValue);
    }
});
</code></pre>

The image below shows the multiple-selection of news items in the News widget designer:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/multipleSelection.JPG)

Once the **Done selecting** button is clicked, you can see the selected news items in the Content view:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/multipleSelection2.JPG)

When the multiple select option is enabled, you could also reorder the selected items in the Selected view of the widget designer. See image below:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/reorderItems.JPG)

This could be configured by the **sf-sortable** attribute. When set to "**true**" you can click on items and move them up or down to be able to reorder them. 

 For more information on single selection of items, see [Using a single items selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).
