This tutorial demonstrates how to add a hierarchical taxon selector in a MVC widget designer's view. You can select taxa from a hierarchical taxonomy like  Categories or a custom classification of your choice. For more information on Categories, see [Hierarchical taxonomies](http://www.sitefinity.com/documentation/documentationarticles/developers-guide/sitefinity-essentials/taxonomies/hierarchical-taxonomies). For more information on custom classifications in Sitefinity, see [Creating custom classifications](http://www.sitefinity.com/documentation/documentationarticles/user-guide/website-content/classifying-your-content/creating-custom-classifications). For more detailed information on selectors in MVC Feather,  see the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

The image below shows a hierarchical selector for the News widget:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/categoriesSelector.JPG)

### Adding a hierarchical taxon selector

1. In your **DesignerView.YourView.json ** file you have to add a **scripts **array. The content of the file should be similar to:

    ```json
{ "Mvc/Scripts/Angular/angular-resource.min.js",
		"client-components/selectors/common/sf-services.js",
		"client-components/selectors/common/sf-selectors.js",
		"client-components/selectors/common/sf-list-selector.js",
		"client-components/selectors/common/sf-items-tree.js",
		"client-components/selectors/taxonomies/sf-hierarchical-taxon-service.js",
		"client-components/selectors/taxonomies/sf-hierarchical-taxon-selector.js",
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
<sf-list-selector
        sf-hierarchical-taxon-selector
	    sf-selected-item="selectedItem" sf-selected-item-id="selectedItemId"
  sf-taxonomy-id="{{taxonomyId}}" sf-dialog-header="Department">
   </sf-list-selector>
 ```

You use the attributes **sf-selected-item** and **sf-selected-item-id**  to access the selected value. If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).

By default the selector will show only categories, but you can modify it to work with a hierarchical taxonomy of your choice. This is done by specifying a **sf-taxonomy-id** attribute which is accepting a scope property holding the GUID of the taxonomy. You can specify the dialog header using **sf-dialog-header** attribute. By default the dialog header will be *Select* but if you set **sf-dialog-header="Department"** the header will be *Select Department*.

To create the scope property, go to your widget controller and put the following code. Then you can access this property using **scope.properties.TaxonomyId.PropertyValue**.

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

private string taxonomyId = "d7831091-e7b1-41b8-9e75-dff32d6a7837";
</code></pre>

The Guid in the sample above represents the Departments taxonomy.  
