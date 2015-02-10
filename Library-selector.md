### Note that the library selector is still beta. In other words this component is under development and is subject to change.

This tutorial demonstrates how to add a library selector in a widget designer's view. For more information on Libraries, see [Libraries](http://docs.sitefinity.com/overview-libraries). For more detailed information on selectors in Feather,  see the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

The image below shows a library selector:

![Image title](Documentation/Images/librarySelector.png)

### Adding a library selector

1. In your **DesignerView.YourView.json ** file you have to add a **scripts **array. The content of the file should be similar to:

    ```json
{
"priority": 1,
  "scripts": [
  "Mvc/Scripts/Angular/angular-resource.min.js",
  "client-components/selectors/common/sf-services.js",
  "client-components/selectors/common/sf-selectors.js",
  "client-components/selectors/common/sf-items-tree.js",
  "client-components/selectors/common/sf-list-selector.js",
  "client-components/selectors/common/sf-selected-items-view.js",
  "client-components/selectors/media/sf-media-service.js",
  "client-components/selectors/media/sf-library-selector.js"
  ]
}
    ```

**NOTE:** For more information on the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

2.	In your designerview-yourview.js place the following snippet right before the definition of your custom view controller:

 ```js
	var designerModule = angular.module('designer');
	angular.module('designer').requires.push('sfSelectors');
```

3.	In your DesignerView.YourView.cshtml place the following element somewhere in the html:

 ```html
<sf-list-selector sf-library-selector sf-media-type="images" sf-selected-item-id="selectedLibraryId" sf-selected-item="selectedLibrary" sf-provider="provider"></sf-list-selector>
 ```

**sf-media-type** is optional attribute that sets the required media type (images, videos, documents). The default value is images.

You use the attributes **sf-selected-item** and **sf-selected-item-id**  to access the selected value. If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).

The values of the attributes are scope properties that you must have added in your widgets controller:

<pre lang="c#"><code>
public string SelectedLibraryId
{
    get;
    set;
}

public string SelectedLibrary
{
    get;
    set;
}
</code></pre>

Use the **sf-provider** attribute to select with which provider you want to work. The attribute value must be a property in your scope that contains the name of the provider.