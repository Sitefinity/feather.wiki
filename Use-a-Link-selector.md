The following sample demonstrates how to add a _Link selector_ in your widget designer. The _Link selector_ generates hyperlinks to a website, a page from this site, a specific anchor in the text, or an e-mail address. 
For more information on how to use the _Link selector_, see [Use Link selector in Content block widget](https://github.com/Sitefinity/feather/wiki/Use-Link-selector-in-Content-block-widget).

![Image title](Documentation/Images/linkSelector.png)

### Adding a link selector

1. In your **DesignerView._YourView_.json** file you have to add a scripts array. The content of the file should be similar to:

    ```json
{
    "priority": 1,
    "scripts": [
        "Mvc/Scripts/Angular/angular-resource.min.js",
        "client-components/selectors/common/sf-services.js",
        "client-components/selectors/common/sf-selectors.js",
        "client-components/selectors/common/sf-list-selector.js",
        "client-components/selectors/common/sf-items-tree.js",
        "client-components/selectors/multi-site/sf-multi-site-service.js",
        "client-components/selectors/multi-site/sf-multisite-page-selector.js",
        "client-components/selectors/multi-site/sf-site-selector.js",
        "client-components/selectors/localization/sf-language-selector.js",
        "client-components/selectors/localization/sf-language-service.js",
        "client-components/selectors/pages/sf-page-service.js",
        "client-components/selectors/pages/sf-page-selector.js",
        "client-components/selectors/tools/sf-link-service.js",
        "client-components/selectors/tools/sf-link-selector.js"
  ]}
    ```

    **NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](List-of-selectors-scripts).

2. In your **designerview-_yourview_.js** place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```

3. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the _Link selector_:

    ```html
<sf-link-selector sf-link-html="link" sf-selected-item="selectedItem" sf-editor-content="editorContent"></sf-link-selector>
    ```

**NOTE**: If you use the _Link selector_ in a text editor, you can select a word or a phrase to convert into a hyperlink. The selected word or hyperlink must be passed to **sf-link-html** attribute. You can use **sf-selected-item** attribute to access the link item generated from the value of **sf-link-html**. 

### Getting or setting the hyperlink

You can use the **sf-link-html** attribute to access the selected value. You must add a property in your widget controller that stores the generated hyperlink:

<pre lang="c#"><code>
public string Link
{
    get;
    set;
}
</code></pre>

Add the following code in your designer's controller: 

```js
designerModule.controller('YourView', ['$scope', 'propertyService', 'sfLinkService', function ($scope, propertyService, linkService) {
	$scope.feedback.showLoadingIndicator = true;

	//Makes call to the controlPropertyService to get the properties for the widgets.
	propertyService.get()
		.then(function (data) {
			if (data) {
				$scope.properties = propertyService.toAssociativeArray(data.Items);
				$scope.link = jQuery($scope.properties.Link.PropertyValue);
			}
		},
		function (data) {
			$scope.feedback.showError = true;
			if (data)
				$scope.feedback.errorMessage = data.Detail;
		})
		.then(function () {
			$scope.feedback.savingHandlers.push(function () {
				var htmlLinkObj = linkService.getHtmlLink($scope.selectedItem);
				$scope.properties.Link.PropertyValue = htmlLinkObj[0].outerHTML;
			});
		})
		.finally(function () {
			$scope.feedback.showLoadingIndicator = false;
		});
}]); 
```

In the code above, you use the _propertyService_ to load the properties from the widget. Next, you create a scope property which holds value of the **Link** property. Then in the designer of your widget you can select what type of hyperlink to create. When you click _Save_ the _getHtmlLink_ function of the _sfLinkService_ is called and you pass the value of **sf-selected-item** attribute. The _getHtmlLink_ function returns a hyperlink and you can save its outerHTML in the **Link** property.

The _Link selector_ has an option to set a hyperlink to an anchor. To do this, you can use the **sf-editor-content** attribute. The attribute value must contain text from which anchors can be extracted. Fox example, you can set the _editorContent_ property in the scope of your designer's controller to have the following value:

```js
$scope.editorContent = "<h2 id='myTitle'>Hello World</div> Some text <span id='mySpan'>some span text</span>";
```

As a result, the anchors _myTitle_ and _mySpan_ appear in the _Anchors_ dropdown box on the _Anchor_ tab.