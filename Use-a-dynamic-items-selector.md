This tutorial demonstrates how to add a dynamic items selector in a designer's view.

###  Prerequisites
Before you begin, please read about the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

### Adding a dynamic items selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"Services/services.js",
	"Services/data-service.js",
	"Selectors/selectors.js",
	"Selectors/list-selector.js",
	"Selectors/dynamic-items-selector.js"
    ]
}
    ```
2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('selectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<list-selector dynamic-items-selector item-type="itemType" selected-item="selectedItem" selected-item-id="selectedId" />
    ```

You can use the attributes **selected-item** and **selected-item-id** to access the selected value.

The **item-type** attribute should contain a name of a property in your scope. In it you have to store the full name of the dynamic content type that you want to work with. You can get that name from the code reference provided on the module builder's administration page. 

### Changing the identifier field of the content type
By default every dynamic content type has a required short text field named **Title** that is utilized for identification in the user interface. You can change the identifier field in the administration page for the content type. To reflect the change, in the selector you have to use the attribute **identifier-field** as shown in the line below.

```html
<list-selector dynamic-items-selector identifier-field="identifier" />
```
The attribute should contain a name of a property in your scope where the name of the identifier field is stored.
