sfTree is a directive which provides functionality for displaying items in a hierarchical manner. It also binds to a item and updates it to the current selected one. The binding is via ng-model, and the property of the bound item is set trough sf-identifier attribute (or 'Id' if such is not provided). It also accepts a function to call when an item is expanded (via calling the toggle(node) function or only by selecting the item (if sf-expand-on-select attribute is present)), expecting a promise with array of items. It has a sf-deselectable attribute - if present, when clicking for the second time on an item, it will be removed from the bound sf-model property (it will become null). It also accepts sf-template-url and sf-item-template-url (and their respective sf-template-assembly and sf-item-template-assembly) for the markup of both items and the tree as a whole. The last attribute is sf-has-children-field. It is used when you call hasChildren(node) function, and if not present will always return that a node has children, until you actually request it's children, receive an empty array as response thus returning false from now on.

## Usage:

The sfTree is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name (sfTree).

Markup:
```HTML
   <sf-tree ng-model="selectedItemId" sf-request-children="requestChildrenCallback(parent)" sf-identifier="Key" sf-has-children-field="IsParent" sf-expand-on-select/>
```
Angular JavaScript:
```Javascript
   scope.requestChildrenCallback = function (parentObj) {
            parentObj = parentObj || {};
            var parent = parentObj.parent;
            var result = $q.defer();

            if (!parent) {
                result.resolve([{ Key: '1', Title:'Title Root 1', IsParent:true }, { Key: '2', Title:'Root 2', IsParent:false }]);
            }
            else {
                result.resolve([{ Key: parent.Key + '#1', Title:'1st child of '+ parent.Key, IsParent:true }, { Key: parent.Key + '#2', Title:'2nd child of '+ parent.Key, IsParent:false }]);
            }

            return result.promise;
        };
```

This example adds 2 root elements to the tree and the first one (as each first child successor) always has 2 children. The above tree will expand when an item is selected (if it has children (IsParrent === true)) due to the presence of sf-expand-on-select attribute. When sf-has-children-field attribute is present, the property that shows if an item has children will be evaluated. If it wasn't there, all items will visually appear as if they have children (until you try to expand the tree and you get a response with empty array - after this the item will no longer appear that it has children). The default identifier property of an item is 'Id'. In all other cases sf-identifier attribute must specify the identifier field name (in the above example - 'Key').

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