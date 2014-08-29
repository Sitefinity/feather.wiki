This tutorial demonstrates how to use a flat selector for a single content item in your designer views. You can select news, blog posts, events, pages, dynamic type items and products.

###  Prerequisites
Before you begin you have to create an MVC widget with custom designer view and AngularJS controller for it. For implementation guidelines check [the sample MVC widget](https://github.com/Sitefinity/feather/wiki/Create-a-MVC-List-widget).

# Using the selector
The selector is part of the **Telerik.Sitefinity.Frontend** assembly. It is implemented as AngularJS directive and to use it you have to:
* Require the needed scripts in your designer.
* Declare a module dependency.
* Drop the selector's tag in a designer view.

## Requiring the scripts
In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:
```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"Services/services.js",
	"Services/generic-data-service.js",
	"Selectors/selectors.js",
	"Selectors/content-selector.js"
  ]
}
```


## Declaring _selectors_ module dependency
The selector's directive is defined in an AngularJs module called **selectors**. The Feather's **designer** module have to require it.

In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('selectors');
```

## Adding the selector's tag in your view
In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:
```html
<content-selector item-type="Telerik.Sitefinity.News.Model.NewsItem" />
```
It will render the title of the selected item and a button to open the selector dialog.

### Configuring the selector
The **item-type** attribute specifies the full type name of the content items that we want to select.

To get or set the selected item, use these attributes:
```html
<content-selector selected-item="selectedItem" selected-item-id="selectedId" item-type="Telerik.Sitefinity.News.Model.NewsItem" />
```
The **selected-item** and **selected-item-id** attributes will create a two-way bindings between the selector's scope and the properties **selectedItem** and **selectedId** in your custom designer's scope.

You can decide to use both attributes or just one of them if you need only the id or the whole item.

For example if you know only the id of an item, you can save it in a scope's property and set the property to the **selected-item-id** attribute. Then when the directive is loaded, it will get the whole item from the Sitefinity's service and set it in the property that is assigned to the **selected-item** attribute.

Here is an example how to bind the selected id to a property of the widget:
```html
<content-selector selected-item-id="properties.SelectedId.PropertyValue" item-type="Telerik.Sitefinity.News.Model.NewsItem" />
```

To change the provider of the data items, set it in a property of your scope and assign it to the **item-provider** attribute of the selector.

### Customizing the selector
You can change the template that is shown when the dialog is closed or you can change the whole template of the directive.

#### Changing the appearance of the closed dialog
By default when you close the dialog you will see the title of the selected item and a button to open the dialog. To change this behavior add html code between the opening and closing tags of the selector's directive. Here is a sample code:
```html
<content-selector selected-item="selectedItem" item-type="Telerik.Sitefinity.News.Model.NewsItem">    
    <alert type="danger" ng-show="showError">{{errorMessage}}</alert>

    <h1>My dialog is closed now.</h1>

    <div ng-hide="showError">
        <span ng-bind="selectedItem.Title"></span>
        <span ng-bind="selectedItem.Id"></span>

        <a href="{{selectedItem.DetailsViewUrl}}">Edit</a>

        <button id="openSelectorBtn" ng-click="open()">Select</button>
    </div>
</content-selector>
```
The html inside the selector's tag will be compiled with the directive's scope. This way you can use the scope's properties `selectedItem`, `selectedItemId`, `itemType`, `itemProvider`, `showError`, `errorMessage`, `contentItems` and `filter`.

**Requirement:** To be able to open the dialog you should have a button with id _openSelectorBtn_ and attribute _ng-click="open()"_

#### Changing the directive's template
You can replace the whole template of the directive. Check this tag:
```html
<content-selector template-assembly="SitefinityWebApp" template-url="templates/custom-selector.html" item-type="Telerik.Sitefinity.News.Model.NewsItem" />
```
The **template-assembly** specifies the assembly where the template is placed.
The **template-url** specifies the path to the template.

The template will be compiled with the scope of the **contentSelector** directive.