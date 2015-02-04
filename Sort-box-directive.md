sfSortBox is a directive which provides functionality for displaying sort options in a select element and binding to the selected one via the sf-model attribute. By default there are 4 values (New-uploaded first, New-modified first, Title (A-Z), Title (Z-A)) with the corresponding sf-model binding values (DateCreated DESC, LastModified DESC, Title ASC, Title DESC)), but you can provide your custom array of options via the sf-sort-options attribute. 

## Usage:

The sfSortBox is a directive with an [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive) that is defined in a module with the same name (sfSortBox).

Markup:
```HTML
   <div sf-sort-box sf-model="sortValue" sf-sort-options="sortItems"></div>
```
Angular JavaScript:
```Javascript
   scope.sortItems= [{
                        title: 'Top rating',
                        value: 'rating'
                    }, {
                        title: 'Most views',
                        value: 'views'
                    }];
   scope.sortValue = scope.sortItems[0].value;
```

This example adds two choices to the sort box, which will be rendered as two options in a select element, having values rating and views. The selected value will be bound to our sortValue variable in the scope.

## Adding sfSortBox in a designer view:

For AngularJs to link the sfSortBox directive in your custom designer view the script of the directive has to be loaded and a dependency to the module has to be added.

1. In your **DesignerView.YourView.json** file you have to add a scripts array. The content of the file should be similar to:

   ```JSON
   {
      "priority": 1,
      "scripts": [
        "client-components/sorting/sf-sort-box.js"
        ]
   }
   ```

1. In your **designerview-yourview.js** place the following snippet right before the definition of your custom view controller:
   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfSortBox');
   ```