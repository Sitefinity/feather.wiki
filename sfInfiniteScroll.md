_Pre-release documentation_
***

**Module name**: sfInfiniteScroll

**JavaScript file**: /Components/sf-infinite-scroll.js

**sfInfiniteScroll** is a directive which provides functionality for infinite scrolling through the items, as an alternative to paging. The implementation is very simple and solves only the core problem, which is to invoke a delegate when more data is needed. The idea of this directive is not to provide eye-candy features, such as loaders etc.

In order to use the directive do following:

1. Decorate the scrolling container with sf-infinite-scroll attribute and set the value of the attribute to the function that should be called when more data is needed.
2. Make sure that the scrolling container has set height

**Example**

HTML:

```HTML
<div style="height:200px;" sf-infinite-scroll="loadData()">
  <ul>
     <li ng-repeat="item in items">{{item}}</li>
  </ul>
</div>
```

JavaScript:

```JavaScript
angular.module('sfSample', ['sfInfiniteScroll'])
        .controller('sampleCtrl', function ($scope) {

            // data items that will be bound
            $scope.items = [];

            // function which loads data. In this case we are just generating
            // sequentially 20 more numbers. In a real world scenario, this function
            // would probably call a service and load data asynchronously.
            $scope.loadData = function () {
                var count = $scope.items.length;
                for (var i = count; i < count + 20; i++) {
                    $scope.items.push(i);
                }
            };

            // load the initial data items
            $scope.loadData(true);

        });
```

The full blown example can be found in Telerik.Sitefinity.Frontend.Samples/Components/sfInfiniteScroll