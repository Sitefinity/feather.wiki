This tutorial demonstrates how to add a dynamic items selector in a MVC widget designer's view. For more information , see [Dynamic content items](http://docs.sitefinity.com/overview-dynamic-modules-and-the-module-builder).For more detailed information on selectors in MVC Feather,  see the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

The following image shows a dynamic items selector for Parent dynamic types **Countries** through the **Cities** MVC widget designer:

![Image title](Documentation/Images/dynamicItemsSelector.JPG)

### Adding a dynamic items selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "components" : ["sf-dynamic-items-selector"]
}
    ```

**NOTE**: for more information on the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-list-selector sf-dynamic-items-selector sf-item-type="itemType" sf-master="true" sf-selected-item="selectedItem" sf-selected-item-id="selectedId" sf-provider="provider" sf-master="true" />
    ```

**sf-master** attribute indicates what kind of items will be displayed. Only "master" items will be loaded when it is set to "true". In this case the deleted items (which are stored in recycle bin) will be omitted. Set this attribute to "false" ("false" is the default value in case you don't add this attribute to the selector) in case you want to display the deleted items as well. 

You can use the attributes **sf-selected-item** and **sf-selected-item-id** to access the selected value. If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).

Use the **sf-provider** attribute to select with which provider you want to work. The attribute value must be a property in your scope that contains the name of the provider.

The **sf-item-type** attribute should contains a name of a property in your scope. In it you have to store the full name of the dynamic content type that you want to work with. You can get that name from the code reference provided on the module builder's administration page. See [Working with the module programmatically](http://docs.sitefinity.com/for-developers-dynamic-modules).

For example if you have a Dynamic module with name "MyCustomModule" and dynamic item type with name "Customtype", you must add a property in your widget's controller that gets/sets the type. Then you can access this property using **scope.properties.ItemType.PropertyValue**. See the code sample below:

<pre lang="c#"><code>
public string ItemType
{
    get
    {
        return this.itemType;
    }

    set
    {
        this.itemType = value;
    }
}

string itemType = "Telerik.Sitefinity.DynamicTypes.Model.MyCustomModule.Customtype";
</code></pre>

### Changing the identifier field of the content type
By default every dynamic content type has a required short text field named **Title** that is utilized for identification in the user interface. You can change the identifier field in the administration page for the content type. To reflect the change, in the selector you have to use the attribute **sf-identifier-field** as shown in the line below.

```html
<sf-list-selector sf-dynamic-items-selector sf-master="true" sf-identifier-field="Title" sf-item-type="itemType" sf-selected-item-id="selectedId" />
```