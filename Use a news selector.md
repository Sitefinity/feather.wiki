This tutorial demonstrates how to add a news selector in a designer's view.

###  Prerequisites
Before you begin, please read about the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

### Adding a news selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"Services/services.js",
	"Services/news-item-service.js",
	"Selectors/selectors.js",
	"Selectors/list-selector.js",
	"Selectors/news-selector.js"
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
<list-selector news-selector selected-item="selectedItem" selected-item-id="selectedId" />
    ```

You can use the attributes **selected-item** and **selected-item-id** to access the selected value.