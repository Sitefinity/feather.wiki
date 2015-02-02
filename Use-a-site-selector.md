The following sample demonstrates how to add a _Site selector_ in your widget designer. The _Site selector_ is used to select different sites defined in your Sitefinity application. For more information on how to use selectors in _Feather_, see [Use a single content items selector](/Use-a-single-content-item-selector).

![Image title](Documentation/Images/SiteSelector.png)

### Adding a site selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/multi-site/sf-multi-site-service.js",
    "client-components/selectors/multi-site/sf-site-selector.js"
    ]
}
    ```

    **NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the _Site selector_:

    ```html
<sf-site-selector sf-site="sfSite"></sf-site-selector>
    ```
**NOTE** If _Sitefinity_ is in _single site_ mode the _Site selector_ is not rendered.

###Getting or setting the selected site

You can use the attributes "**sf-site**" to access the selected site. The value of the attribute is a scope property (“sfSite”) that you must add in your widgets controller:

 <pre lang="c#"><code>
public string Site
{
    get;
    set;
}
</code></pre>

The “sfSite” property has the following JSON structure:

 <pre lang="javascript"><code>
{"CultureDisplayNames" : [values],
 "Id" : [Guid],
 "IsAllowedConfigureModules" : [false/true],
 "IsAllowedCreateEdit" : [false/true],
 "IsAllowedSetPermissions" : false,
 "IsAllowedStartStop" : false,
 "IsDefault" : false,
 "IsDeleteable" : false,
 "IsOffline" : false,
 "Name" : "site2",
 "SiteMapRootNodeId" : [Guid],
 "SiteUrl" : [Url],
 "UIStatus" : "[Online/Offline]"}
</code></pre>

**NOTE** If you don’t supply a value for the  ‘sfSite’ , the _Site selector_ selects the default Sitefinity backend site. 