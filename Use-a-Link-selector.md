This tutorial demonstrates how to add a link selector in a designer’s view. This selector will provide you with the functionality to generate hyperlinks to a website, a page from this site, a specific anchor in the text, or an e-mail address. For more information on how to use the link selector, see [Use Link selector in Content block widget](https://github.com/Sitefinity/feather/wiki/Use-Link-selector-in-Content-block-widget).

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

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```

3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-link-selector sf-link-html="link" sf-selected-item="selectedItem" sf-editor-content="editorContent"></sf-link-selector>
    ```

If you use the link selector in a text editor, you can select a word or a phrase which you want to make to a hyperlink. This selected word or hyperlink must be passed to **sf-link-html** attribute. You can use **sf-selected-item** attribute to access the link item which is generated from the value of **sf-link-html**. 

For example, add a property in your widget controller that will store the generated hyperlink:

<pre lang="c#"><code>
public string Link
{
    get;
    set;
}
</code></pre>

Then add the following code in the designer's controller: 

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

When the properties from the widget are loaded create a property in the scope which is a link generated from the value in the **Link** property. Then in the designer you can select what type of hyperlink you want to create. When you _Save_ is clicked call _sfLinkService_ function _getHtmlLink_ and pass the value of **sf-selected-item** attribute. This function will return a hyperlink and you can save its outerHTML to the **Link** property.

The link selector has an option to set a hyperlink to a place in the text. To do that you have to use **sf-editor-content** attribute and its value must contains a text from which an anchors can be extract. Fox example, you have a property _editorContent_ in your scope and its value is:

```js
$scope.editorContent = "<h2 id='myTitle'>Hello World</div> Some text <span id='mySpan'>some span text</span>";
```

Then the anchors _myTitle_ and _mySpan_ appear in the Anchors dropdown box on the Anchor tab.