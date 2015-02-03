sfTree is a directive which provides functionality for displaying items in a hierarchical manner. It also binds to a item and updates it to the current selected one. The binding is via ng-model, and the property of the bound item is set trough sf-identifier attribute (or 'Id' if such is not provided). It also accepts a function to call when an item is expanded (via calling the toggle(node) function or only by selecting the item (if sf-expand-on-select attribute is present)), expecting a promise with array of items. It also accepts sf-template-url and sf-item-template-url (and their respective sf-template-assembly and sf-item-template-assembly) for the markup of both items and the tree as a whole. The last attribute is sf-has-children-field. It is used when you call hasChildren(node) function, and if not present will always return that a node has children, until you actually request it's children, receive an empty array as response thus returning false from now on.  

## Usage:

The sfTree is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name (sfTree).

Markup:
```HTML
   <sf-tree ng-model="selectedItemId" sf-request-children="requestChildrenCallback(parent)" />
```
Angular JavaScript:
```Javascript
   scope.requestChildrenCallback = function (parentObj) {
            parentObj = parentObj || {};
            var parent = parentObj.parent;
            var result = $q.defer();

            if (!parent) {
                result.resolve([{ Id: '1', Title:'Title Root 1' }, { Id: '2', Title:'Root 2' }]);
            }
            else {
                result.resolve([{ Id: parent.Id + '#1', Title:'1st child of '+ parent.Id }, { Id: parent.Id + '#2', Title:'2nd child of '+ parent.Id }]);
            }

            return result.promise;
        };
```

This example adds 2 root elements to the tree and on expand always returns two new children.

## Adding sfTree in a designer view:

For AngularJs to link the sfTree directive in your custom designer view the script of the directive has to be loaded and a dependency to the module has to be added.

1. In your **DesignerView.YourView.json** file you have to add a scripts array. The content of the file should be similar to:

   ```JSON
   {
      "priority": 1,
      "scripts": [
        "client-components/collections/sf-tree.js"
        ]
   }
   ```

1. In your **designerview-yourview.js** place the following snippet right before the definition of your custom view controller:
   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfTree');
   ```