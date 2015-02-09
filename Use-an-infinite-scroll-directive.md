You use _Feather_ **sfInfiniteScroll** directive when you create custom designers for your widgets. This directive provides functionality for infinite scrolling through the items as an alternative to paging. 

When more data is required, the implementation of the directive invokes a delegate. The **sfInfiniteScroll** is a directive with an isolated scope that is defined in a module with the same name: **sfInfiniteScroll**. For more information, see [isolated scope](https://docs.angularjs.org/guide/directive#isolating-the-scope-of-a-directive).

To add the infinite scroll directive:

1. In your **DesignerView.YourView.json** file, add a scripts array. As a result, the file content looks similar to this:

   ```JSON
   {
      "priority": 1,
      "scripts": [
        "client-components/collections/sf-infinite-scroll.js"
        ]
   }
   ```

2. In your **DesignerView-YourView.js** file, right before the definition of your custom view controller, place the following code snippet:
   ```Javascript
   var designerModule = angular.module('designer');
   angular.module('designer').requires.push('sfInfiniteScroll');
   ```
3. In your **DesignerView._YourView_.cshtml** file, place the following tag where you want to render the **sfInfiniteScroll** directive:

    ```HTML
   <ul sf-infinite-scroll="loadMore()" style="height: 100px;">
      <li ng-repeat="item in items">{{item}}</li>
   </ul>
    ```
    **NOTE**: The height of the element must be limited in order for a scroll to be displayed.
4. In your designer's controller, add the following code:
    ```Javascript
designerModule.controller('YourViewCtrl', ['$scope', function ($scope) {
    	$scope.items = [];
    
    	$scope.loadMore = function () {
    		var count = $scope.items.length;
    		for (var i = count; i < count + 20; i++) {
    			$scope.items.push(i);
    		}
    	};
    
    	$scope.loadMore();
}]);
    ```
    The code above generates 20 sequential numbers that are added to the items collection each time the element with an infinite scroll is scrolled to the bottom. 
    In a more realistic scenario, this function can call a service and load data asynchronously.
