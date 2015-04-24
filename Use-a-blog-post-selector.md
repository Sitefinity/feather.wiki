This tutorial demonstrates how to add a blog post selector in a designer's view. For more information on Blog post items in Sitefinity, see [Blogs and blog posts](http://www.sitefinity.com/documentation/documentationarticles/developers-guide/sitefinity-essentials/modules/blogs). For more information on selectors in MVC, see principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

###  Prerequisites
You must have at least one Blog post item created in order to use the selector. For more information, see [Create blog posts](http://docs.sitefinity.com/create-blog-posts)

### Adding a blog post selector

1. In your **DesignerView._YourView_.json** file you have to add a **components** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "components" : ["sf-blog-post-selector"]
}
    ```

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-list-selector sf-blog-post-selector sf-multiselect="true" sf-sortable="true" 
sf-provider="providerName"
sf-selected-ids ="selectedItemsIds"></sf-list-selector>
    ```

The values of the attributes are scope properties that you must have added in your widgets controller. As the **sf-multiselect** is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).

Use the **sf-provider** attribute to select with which provider you want to work. The attribute value must be a property in your scope that contains the name of the provider.