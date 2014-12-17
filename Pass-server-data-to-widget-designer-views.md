Sometimes you may need to access some data that is not available on the client side. This article will show you how to pass server data to your designer view client scripts without making service calls.

Instead of rendering hidden input tags or inline scripts inside your razor views you can use our new angular service that will store the information for you. It works as a directive applied as a tag.

Here is an example that demonstrates how to get current server time:

1. Add this to the razor template of your view:

        <server-data current-time="@DateTime.Now()"></server-data>
        
        <h1>{{currentTime}}</h1>

1. Add `serverDataModule` to the dependencies of the module which defines the controller of the view and resolve `serverData` inside the controller itself:

        var sampleModule = angular.module('sampleModule', ['serverDataModule']);
        angular.module('designer').requires.push('sampleModule');

        sampleModule.controller('SampleCtrl', ['$scope', 'serverData',
            function ($scope, serverData) {
                serverData.refresh();

                $scope.currentTime = serverData.get('currentTime');
            }]);

Note that attribute names are converted to camelCase when stored in serverData. Calling `serverData.referesh();` will ensure that the data is gathered from the currently rendered markup.