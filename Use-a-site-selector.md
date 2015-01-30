This tutorial demonstrates how to add a site selector in a designer's view. This selector will provide you with the functionality to select diferent site defined in Sitefinity backend. For more information on selectors in MVC, see principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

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
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-site-selector sf-site="sfSite"></sf-site-selector>
    ```

You can use the attributes "**sf-site**" to access the selected site. The value of the attribute is a scope property (“sfSite”) that you must have added in your widgets controller:

 <pre lang="c#"><code>
public string Site
        {
            get;
            set;
        }
</code></pre>

The “sf-site” has the following JSON properties structure:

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

If you don’t supply a ‘sfSite’ value, the selector will initially select the default Sitefinity backend site. The selector won’t be rendered if Sitefinity is in single site mode.