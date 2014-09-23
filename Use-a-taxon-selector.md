This tutorial demonstrates how to add a taxon selector in a designer's view. You can select taxa from a flat taxonomy like tags or a custom one.

###  Prerequisites
Before you begin, please read about the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

### Adding a taxon selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"Services/services.js",
	"Services/flat-taxon-service.js",
	"Services/taxonomy-service.js",
	"Selectors/selectors.js",
	"Selectors/list-selector.js",
	"Selectors/taxon-selector.js"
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
<list-selector taxon-selector selected-item="selectedItem" selected-item-id="selectedId" />
    ```

You can use the attributes **selected-item** and **selected-item-id** to access the selected value.

By default the selector will show only tags, but you can modify it to work with a taxonomy of your choice. This is done by specifying a **taxonomy-id** attribute which is accepting a scope property holding the GUID of the taxonomy:
```html
<list-selector taxon-selector taxonomy-id="taxonomyId" />
```