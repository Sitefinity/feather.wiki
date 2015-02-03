The following sample demonstrates how to add a _Multisite page selector_ in your widget designer. 
The _Multisite page selector_ is used to select different pages, based on the sites and available languages defined in your Sitefinity application. For more information on basic page selector, see [Use a page selector](Use-a-page-selector).

![Image title](Documentation/Images/MultiSitePageSelector.png)

### Adding a multisite page selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
    "priority": 1,
    "scripts": [
        "Mvc/Scripts/Angular/angular-resource.min.js",
        "client-components/selectors/common/sf-services.js",
        "client-components/selectors/common/sf-selectors.js",
        "client-components/selectors/multi-site/sf-multi-site-service.js",
        "client-components/selectors/multi-site/sf-multisite-page-selector.js",
        "client-components/selectors/multi-site/sf-site-selector.js",
        "client-components/selectors/localization/sf-language-selector.js",
        "client-components/selectors/localization/sf-language-service.js",
        "client-components/selectors/common/sf-list-selector.js",
        "client-components/selectors/common/sf-items-tree.js",
        "client-components/selectors/pages/sf-page-service.js",
        "client-components/selectors/pages/sf-page-selector.js"
    ]
}

    ```
    **NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](List-of-selectors-scripts).

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the _Multisite page selector_:

    ```html
<sf-multisite-page-selector sf-site="sfSite"
        sf-culture="sfCulture"
        sf-selected-item="sfSelectedItem.selectedPage"
        sf-selected-item-id="sfSelectedItem.pageId"
        sf-bind-on-load="true">
</sf-multisite-page-selector>
    ```
    **NOTE** The dropdown for the culture is automatically populated with the cultures available for the currently selected site. If Sitefinity is in single site mode the site dropdown is not rendered.

###Getting or setting the selected site

You can use the attributes **sf-selected-item** and **sf-selected-item-id** to access the selected value. The values of the attributes are scope properties that you must add in your widgets controller:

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

Use the **sf-site** and **sf-culture** attributes to specify which site and culture are selected by default. The attribute values are updated as soon as the user selects a different site or culture from the dropdowns. 