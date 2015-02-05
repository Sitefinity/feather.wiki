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

4. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the _'sfCollection'_:

    ```html
<sf-collection 
       sf-data="items"
       sf-model="[selectedItem]"
       sf-multiselect="[false/true]"
       sf-identifier="[Title]" 
       sf-deselectable="[false/true]"
       sf-template-url="[path to your template]"></sf-collection>
    ```
The required ‘sf-data’ attribute represents the items loaded by the _‘sfCollection’_ directive. The                   ‘sf-multiselect’ attribute is an optional attribute which is used for configure the directive in single or multiple selection mode depending on the value provided. The ‘sf-model’ is another optional attribute that provides the selected item (in single mode) or items (in multi select mode).  The ‘sf-identifier’ attribute specifies the property which value will be exposed in the ‘sf-model’ collection. The _‘sfCollection’_ directive will initialize this property to ‘Id’ if user doesn’t specify any. The _‘sfCollection’_ directive doesn’t expose any visual representation by default so user should provide a ‘sf-template-url’ attribute in order to set its html template view. The _'sfDeselectable'_ attribute specifies if selected item should be removed or not form the array of selected items. Set its value to _'true'_ if you want to remove from collection, otherwise set it to false.

The _‘sfCollection’_ directive emits a custom selection event in order to provide notification when item is selected. Follow the code bellow in order to subscribe to the event:

`scope.$on('sf-collection-item-selected', function (event, item) {
       });
`

The '_sfCollection’s_' scope provides two addition methods(switchToGrid/ switchToList) for switching between ‘grid’ and ‘list’ mode. User should provide two css styles in the custom _‘sfCollection’_ template in order to utilize this functionality. 'sf-collection-grid' is the css that will be apllied when '_sfCollection’s_' is in 'Grid' mode and 'sf-collection-list' is the css that will be apllied when '_sfCollection’s_' is in 'List' mode. Follow the code snippet bellow with a simple custom template with the two css styles defined and the two buttons bound to the 'switchToGrid' and 'switchToList' methods:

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