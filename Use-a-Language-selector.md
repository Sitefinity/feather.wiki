The following sample demonstrates how to add a _Language selector_ in your widget designer. The _Language selector_ is used to select diferent culture defined in your _Sitefinity_ application. For more information on how to use selectors in _Feather_, see [Use a single content item selector](Use-a-single-content-item-selector).

![Image title](Documentation/Images/LanguageSelector.png)

### Adding a language selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/localization/sf-language-selector.js",
    "client-components/selectors/localization/sf-language-service.js"
    ]
}
    ```

    **NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](List-of-selectors-scripts).

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the _Language selector_:

    ```html
<sf-language-selector sf-site="sfSite" sf-culture="sfCulture"></sf-language-selector>
    ```
**NOTE** The “**sf-site**” attribute is required for the _Language selector_. 

### Getting or setting the selected culture

The **sf-site** attribute is used for loading the culture for the given site provided by this attribute. You can use the optional attribute **sf-culture** to access the selected culture. The value of this attributes are scope properties (_sfCulture_ and _sfSite_) that you must add in your widgets controller:

 <pre lang="c#"><code>
  public string Culture
  {
     get;
     set;
  }

  public string Site
  {
    get;
    set;
  }
</code></pre>

If you don’t supply a _sfSite_ attribute value the _Language selector_ is not rendered . The _Language selector_ can be combined to work alongside a _Site selector_ to display the selected site's available cultures.

The **sf-site** has the following JSON properties structure:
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

The **sf-culture** has the following JSON properties structure:
<pre lang="javascript"><code>
{"Culture":["en"],
"DisplayName":["English"],
"FieldSuffix":["Value"],
"IsDefault":[true],
"Key":["english-en"],
"ShortName":["en"],
"SitesNames":["site1","site2"],
"SitesUsingCultureAsDefault":["site1","site2"],
"UICulture":["en"]}
</code></pre>