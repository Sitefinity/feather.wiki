This tutorial demonstrates how to add a taxon selector in a MVC widget designer's view. You can select taxa from a flat taxonomy like  Tags or a custom classification. For more information on Tags, see [Flat taxonomies](http://www.sitefinity.com/documentation/documentationarticles/developers-guide/sitefinity-essentials/taxonomies/flat-taxonomies). For more information on custom classifications in Sitefinity, see [Creating custom classifications](http://www.sitefinity.com/documentation/documentationarticles/user-guide/website-content/classifying-your-content/creating-custom-classifications).For more detailed information on selectors in MVC Feather,  see the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

The image below shows a flat taxon selector for the News widget:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/tagsSelector.JPG)

### Adding a flat taxon selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/common/sf-list-selector.js",
	"client-components/selectors/taxonomies/sf-flat-taxon-service.js",
	"client-components/selectors/taxonomies/sf-taxon-selector.js"
    ]
}
    ```
2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-list-selector sf-taxon-selector sf-selected-item="selectedItem" sf-selected-item-id="selectedId" />
    ```

You can use the attributes **sf-selected-item** and **sf-selected-item-id** to access the selected value. If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).

By default the selector will show only tags, but you can modify it to work with a taxonomy of your choice. This is done by specifying a **sf-taxonomy-id** attribute which is accepting a scope property holding the GUID of the taxonomy:
```html
<sf-list-selector sf-taxon-selector sf-taxonomy-id="{{taxonomyId}}" sf-selected-item-id="selectedId" />
```

To create the scope property, go to your widget's controller and put the following code. Then you can access this property using **scope.properties.TaxonomyId.PropertyValue**.

<pre lang="c#"><code>
public string TaxonomyId
{
    get
        {
            return this.taxonomyId;
       }

    set
    {
        this.taxonomyId = value;
    }
}

private string taxonomyId = "cb0f3a19-a211-48a7-88ec-77495c0f5374";
</code></pre>