The following article explains the basic principles of using the _‘sfCollection’_ directive. This directive provides functionality to display a collection of items and also selecting single or multiple items as well.  

### Adding a 'sfCollection' in a custom Designer
Very often one would like to customize a widget designer in order to fulfill the specific business requirements. In this line of thoughts you can add tge 'sfCollection' directive to your custom designer by doing the following:
 
1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	  "Mvc/Scripts/Angular/angular-resource.min.js",
      "client-components/selectors/common/sf-services.js",
      "client-components/collections/sf-collection.js"
    ]
}
    ```

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
    angular.module('designer').requires.push('sfCollection');
    ```

3. Your designer controller may expose the following scope items in order to bind them to the 'sfCollection'.

  ```js
     angular.module('designer')
           .controller('SimpleCtrl',
                      ['$scope', 'propertyService', 'serverContext',
                       function ($scope, propertyService, serverContext) {

                           $scope.items = [{ Id: '1', Title: "Folder1" },
                                           { Id: '2', Title: "Folder2" },
                                           { Id: '3', Title: "Folder3" }];
                       }]);
    ```

4. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the _sfCollection_:

    ```html
<sf-collection 
       sf-data="items"
       sf-model="[selectedItem]"
       sf-multiselect="[false/true]"
       sf-identifier="[Title]" 
       sf-deselectable="[false/true]"
       sf-template-url="[path to your template]"></sf-collection>
    ```
  The _sf-collection_ tag exposes the following attributes:
    * _sf-data_  
    Represents the items loaded by the _sfCollection_ directive. This attribute is required.
    * _sf-model_  
    Provides the selected item or items when in single or multi select mode, respectively.  
    * _sf-multiselect_  
    Used to configure the directive in single or multiple selection mode. This attribute is optional.
    * _sf-identifier_  
    Specifies which property value is to be exposed in the _sf-model_ collection. If this attribute is not specified the _sfCollection_ directive initialize this property to _Id_. 
    * _sf-deselectable_  
    Specifies if the selected item should be removed from the array of selected items. Set this value to _true_ if you want to remove the item from collection.
    * _sf-template-url_  
    The _sfCollection_ directive doesn’t expose any visual representation by default. You must provide a value for the _sf-template-url_ attribute in order to set the html template view. For example, if your template view is named **SfCollectionTemplate.html** and it's located in the same folder as the **DesignerView._YourView_.cshtml**, the value of the attribute shold look like `sf-template-url="SfCollectionTemplate.html"`.

The _sfCollection_ directive emits a custom selection event in order to provide notification when item is selected. Use the following code in order to subscribe to the event:

`$scope.$on('sf-collection-item-selected', function (event, item) {
       });
`

The _sfCollection_’s scope provides two addition methods for switching between ‘Grid’ and ‘List’ mode:
* switchToGrid()
* switchToList()  

You must provide two css styles in the custom _sfCollection_ template in order to utilize this functionality. 'sf-collection-grid' is the css that will be apllied when '_sfCollection’s_' is in 'Grid' mode and 'sf-collection-list' is the css that will be apllied when '_sfCollection’s_' is in 'List' mode. Follow the code snippet bellow with a simple custom template with the two css styles defined and the two buttons bound to the 'switchToGrid' and 'switchToList' methods:

   ```html
<div id="grid">
    <li ng-repeat="item in items" class="col-md-4" ng-click="select(item)">
        {{::item.Title}}
    </li>
</div>

<div id="list">
    <li ng-repeat="item in items" ng-click="select(item)">
        {{::item.Title}}
    </li>
</div>

<div>
    <button ng-click="switchToGrid()">Grid</button>
    <button ng-click="switchToList()">List</button>
</div>

<style>
    .sf-collection-grid > div#list {
        display: none;
    }

    .sf-collection-list > div#grid {
        display: none;
    }
</style>