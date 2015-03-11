You use Feather **sfSortBox** directive when you create custom designers for your widgets. This directive provides functionality for displaying sort options. 

To add the sort box directive:

1. In the **DesignerView.YourView.json** file, add a scripts array. The content of the file should be similar to:

   ```JSON
   {
      "priority": 1,
      "scripts": [
        "Mvc/Scripts/Angular/angular-resource.min.js",
        "client-components/selectors/common/sf-services.js",
        "client-components/sorting/sf-sort-box.js"
        ]
   }
   ```
2. In the **designerview-yourview.js** file, place the following snippet right before the definition of your custom view controller:

   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfSortBox');
   ```
3. In the **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfSortBox** directive:
    ```HTML
   <div sf-sort-box sf-model="sortValue" sf-sort-options="sortItems"></div>
    ```  
    The **sfSortBox** directive exposes the following attributes:
    * **sf-sort-options**  
    Accepts an array with sort options. If no value is provided for this attribute the **sfSortBox** directive uses the default sort options:  
      * _Last created first_ - _DateCreated DESC_  
      * _Last modified first_ - _LastModified DESC_  
      * _Title (A-Z)_ - _Title ASC_  
      * _Title (Z-A)_ - _Title DESC_  
    * **sf-model**  
  Accepts a scope variable that references the selected sort option value.
  
4. In your designer's controller, add the following code:
    ```Javascript
designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
    	$scope.sortItems = [{
    		title: 'Top rating',
    		value: 'rating'
    	}, {
    		title: 'Most views',
    		value: 'views'
    	}];
    
    	$scope.sortValue = $scope.sortItems[0].value;
}]);
    ```
    The code above assigns an array of custom sort options to the scoped variable **sortItems**. This adds two choice options to the sort box with values _rating_ and _views_, respectively. When selected, the value of the choice option is bound to the scope variable **sortValue**.