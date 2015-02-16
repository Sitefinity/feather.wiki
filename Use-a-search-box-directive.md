You use the **sfSearchBox** to enable the visitors to search your website. The directive provides interface for user input used by the searching functionality. 

Following is a list of the directive attributes and descriptions:

<table>
<tr>
<td>
<strong>Attribute</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
<strong>sf-action</strong>
</td>
<td>
This attribute accepts a delegate to a function with one argument defined in the current scope. The search box invokes this delegate when the typed text is to be applied.
</td>
</tr>
<tr>
<td>
<strong>sf-min-text-length</strong>
</td>
<td>
This attribute is an optional parameter. It is an integer specifying what is the minimum length of user input, so that the **sfSearchBox** directive calls **sfAction**. For example, if you set this attribute to **-1**, then the directive invokes **sfAction** on any change in the search box, independently of the length of the input.
</td>
</tr>
<tr>
<td>
<strong>sf-placeholder</strong>
</td>
<td>
This attribute is an optional parameter. It enables you to specify a [placeholder](http://www.w3schools.com/tags/att_input_placeholder.asp) for the input without changing the template.
</td>
</tr>
<tr>
<td>
<strong>sf-enable-suggestions</strong>
</td>
<td>
This attribute activates the suggestions functionality. To use the functionality, you must combine the **sf-enable-suggestions** attribute with the  **sfGetSuggestions** attribute below.
</td>
</tr>
<tr>
<td>
<strong>sf-get-suggestions</strong>
</td>
<td>
When you use the **sfEnableSuggestions** attribute, the **sfGetSuggestions** attribute accepts a delegate to a function with one argument defined in the current scope. This function must always return a promise that resolves into an array of strings that present the appropriate suggestions for the query provided in the arguments.
</td>
</tr>
<tr>
<td>
<strong>sf-clear-search-string</strong>
</td>
<td>
This attribute clears the text typed in search box. The value of the attribute must be a property in your scope.
</td>
</tr>
</table>


The **sfSearchBox** is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name *sfSearchBox*. You can use the directive as an attribute or as an element.

The following example passes a delegate to the search box to let the directive choose when the query needs to be applied, based on the attributes. In addition, you enable the suggestions functionality and define a *suggest* function. The function calls a service that gets items based on the current query. The resulting promise is returned after extracting the titles of the items.

Markup:
```HTML
   <sf-search-box sf-placeholder="Narrow by typing" sf-action="applyQuery(query)" sf-enable-suggestions sf-get-suggestions="suggest(query)" sf-clear-search-string="clearSearch"> </sf-search-box>
```
Angular JavaScript:
```Javascript
   scope.applyQuery = function (query) {
      scope.query = query;
   };

   scope.suggest = function (query) {
      return itemService.getItemsContaining(query).then(function (data) {
         return data.map(function (item) { return item.title });
      });
   };
```

#### Add a sfSearchBox directive

The following example demonstrates how to add a search box directive in a widget designer's view.

To enable *AngularJavaScript* to link the **sfSearchBox** directive in your custom designer view, you must load the script of the directive and add a dependency to the module:

1. In the **DesignerView.YourView.json** file, add a scripts array. As a result, the file content should be similar to the following:

   ```JSON
   {
      "scripts": [
        "client-components/search/sf-search-box.js"
        ]
   }
   ```

1. In the **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:
   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfSearchBox');
   ```