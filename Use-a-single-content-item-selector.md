In many cases you want to implement selectors in your widget designers either choosing a single or multiple items. The following article explains the basic principles of using a single item selector in MVC for different items as dynamic items, news items or taxa from a flat taxonomy.These selectors use standart Sitefinity services to get the corresponding items (like NewsService to get all created News items) and set the selected items into the designer properties. For convenience  the news selector will be used in the following sample.

###  Prerequisites
You must have MVC widget created with custom designer view and AngularJS controller for it. For more information, see [Create a MVC List widget](https://github.com/Sitefinity/feather/wiki/Create-a-MVC-List-widget).

# Using the selectors
The selectors are part of the **Telerik.Sitefinity.Frontend** assembly. They are implemented as AngularJS directives. In order to use them you need to follow the  following steps:

* Reference the needed scripts in your designer.
* Declare a module dependency.
* Add the selector in the designer view.

## Referencing the scripts
In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:
```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/news/sf-news-item-service.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/common/sf-list-selector.js",
	"client-components/selectors/news/sf-news-selector.js"
  ]
}
```

## Declaring _selectors_ module dependency
The selector's directive is defined in an AngularJs module called **sf-selectors**. The Feather's **designer** module have to reference it.

**NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
```

## Adding the selector in your designer view
In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

```html
<sf-list-selector sf-news-selector />
```
*NOTE*: By convention the selector attribute must be preceded by a **"sf"** prefix followed by the type of the selector concatenated with "-" (dash) - sf-news-selector.

It will render the title of the selected item and a button to open the selector dialog.

# Getting or setting the selected item

To get or set the selected item, use these attributes:

```html
<sf-list-selector sf-news-selector sf-selected-item="selectedItem" sf-selected-item-id="selectedId" />
```

The **sf-selected-item** and **sf-selected-item-id** attributes will create a two-way bindings between the selector's scope and the properties **selectedItem** and **selectedId** in your custom designer's scope.

You can decide to use both attributes or just one of them depending whether you need only the id or the whole item.

For example if you know only the id of an item, you can save it in a scope's property and set the property to the **sf-selected-item-id** attribute. Then when the directive is loaded, it will get the whole item from the Sitefinity's service and set it in the property that is assigned to the **sf-selected-item** attribute.

Here is an example how to bind the selected id to a property of the widget:

```html
<sf-list-selector sf-news-selector sf-selected-item-id="properties.SelectedId.PropertyValue" />
```
The **SelectedId** property must be created in the controller of your widget. For example:

<pre lang="c#"><code>
public string SelectedId
{
    get;
    set;
}
</code></pre>

If you want to use **sf-selected-item** attribute you must add a property in your widgets controller:

<pre lang="c#"><code>
public string SelectedItem
{
    get;
    set;
}
</code></pre>

Then add the following code in the designer's controller:

<pre lang="js"><code>
$scope.$watch('properties.SelectedItem.PropertyValue', function (newValue, oldValue) {
    if (newValue) {
        $scope.selectedItem = JSON.parse(newValue);
    }
});

$scope.$watch('selectedItem', function (newValue, oldValue) {
    if (newValue) {
        $scope.properties.SelectedItem.PropertyValue = JSON.stringify(newValue);
    }
});
</code></pre>

Now you can bind **sf-selected-item** attribute to the property **selectedItem** from the designer's scope.

# Customizing the selector
You can change the template that is shown when the dialog is closed or you can change the whole template of the selector.

#### Changing the appearance of the closed dialog
By default when you close the dialog you will see the title of the selected item and a button to open the dialog. To change this behavior add html code between the opening and closing tags of the selector's directive. Here is a sample code:

```html
<sf-list-selector sf-news-selector sf-selected-item="selectedItem">    
    <alert type="danger" ng-show="showError">{{errorMessage}}</alert>

    <h1>My dialog is closed now.</h1>

    <div ng-hide="showError">
        <span ng-bind="selectedItem.Title"></span>
        <span ng-bind="selectedItem.Id"></span>

        <a href="{{selectedItem.DetailsViewUrl}}">Edit</a>

        <button class="openSelectorBtn" ng-click="open()">Select</button>
    </div>
</sf-list-selector>
```
The html inside the selector's tag will be generated using the directive's scope. This way you can use the scope's properties `selectedItem`, `selectedItemId`, `showError`, `errorMessage`, `items` and `filter`.

**Requirement:** To be able to open the dialog you should have a button with class _openSelectorBtn_ and attribute _ng-click="open()"_

#### Changing the selector's template
You can replace the whole template of the selector. See the following example:

```html
<sf-list-selector sf-news-selector sf-template-assembly="SitefinityWebApp" sf-template-url="templates/custom-selector.html"/>
```
The **sf-template-assembly** specifies the assembly where the template is placed. This means that you can put the template in any assembly that you wish to.
The **sf-template-url** specifies the path to the template.

The template will be compiled with the scope of the **sf-list-selector** directive.

#### Changing the buttons' text

You can change the text for the select and change buttons in the selector. See the following example:

```html
<sf-list-selector sf-news-selector sf-select-button-text="Select news..." sf-change-button-text="Change news..."></sf-list-selector>
```

The **sf-select-button-text** specifies the text for the button that appears when no items are selected. The default value for this button is *Select*. The **sf-change-button-text** specifies the text for the button that appears when there are selected items. If not specified the default value for it is *Change*.

With that tutorial you are ready to build single-item selectors for your MVC widgets.

To see how to create specific selectors tutorials, see [dynamic items selector] (https://github.com/Sitefinity/feather/wiki/Use-a-dynamic-items-selector), [news selector](https://github.com/Sitefinity/feather/wiki/Use-a-news-selector), [taxon selector](https://github.com/Sitefinity/feather/wiki/Use-a-flat-taxon-selector), [hierarchical taxon selector](https://github.com/Sitefinity/feather/wiki/Use-a-hierarchical-taxon-selector), [page selector](https://github.com/Sitefinity/feather/wiki/Use-a-page-selector) to your designer's view. 

For more information on multiple selection of items, see [Using a multiple items selector](https://github.com/Sitefinity/feather/wiki/Use-a-multiple-content-item-selector).