The role selector enables you to display a list of all existing roles defined in your website. You can use the selector in the frontend or backend of your site. For example, you can use the selector on a page or in a widget designer.
For more information on roles in Sitefinity, see [Roles](http://docs.sitefinity.com/overview-roles). For more information on selectors in _Feather_, see [Using a content selector](Use-a-single-content-item-selector).

The following image is an example of a role selector:
![Image title](Documentation/Images/roleSelector.PNG)

### Add a roles selector

In this example, you add a role selector in a widget designer's view. To add the role selector:

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/common/sf-list-selector.js",
	"client-components/selectors/identity/sf-roles-service.js",
	"client-components/selectors/identity/sf-role-selector.js"
    ]
}
    ```

    **NOTE**: For more information on the scripts that you must load, see [List of selectors scripts](https://github.com/Sitefinity/feather/wiki/List-of-selectors-scripts).

2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag where you want to render the role selector:

    ```html
<sf-list-selector sf-role-selector sf-selected-item="selectedItem" sf-selected-item-id="selectedId"></sf-list-selector>
    ```
    **NOTE:** To prevent the selector from displaying specific roles you can use the **sf-hide-roles** attribute.
    ```html
<sf-list-selector sf-role-selector sf-hide-roles="Owner, Anonymous, Authenticated, Everyone"></sf-list-selector>
    ```

#### Get and set the selected item

1. The values of the attributes are scope properties that you must add in your widgets controller:
    <pre lang="c#"><code>
    public object SelectedItem
    {
        get;
        set;
    }  
    
    public string SelectedId
    {
        get;
        set;
    }
    </code></pre>

2. Add the following code in your designer's controller:
    ```js
     designerModule.controller('YourViewCtrl', ['$scope', 'propertyService', function ($scope, propertyService) {
        propertyService.get()
        .then(function (data) {
            if (data) {
                $scope.properties = propertyService.toAssociativeArray(data.Items);
                $scope.selectedId = $.parseJSON($scope.properties.SelectedId.PropertyValue);
                $scope.selectedItem = $.parseJSON($scope.properties.SelectedItem.PropertyValue);
            }
        },
        function (data) {
            $scope.feedback.showError = true;
            if (data)
                $scope.feedback.errorMessage = data.Detail;
        })
        .finally(function () {
            $scope.feedback.showLoadingIndicator = false;
        });

        $scope.$watch('selectedId', function (newValue, oldValue) {
            if (newValue) {
                $scope.properties.SelectedId.PropertyValue = JSON.stringify(newValue);
            }
        });

        $scope.$watch('selectedItem', function (newValue, oldValue) {
            if (newValue) {
                $scope.properties.SelectedItem.PropertyValue = JSON.stringify(newValue);
            }
        });
    }]);
    ```
    
    In the code above, you use the **propertyService** to load the properties from the widget. Next, you create a scope property to hold the value of the **selectedItemId** and **selectedItem**. Finally, you subscribe for any changes in the scope.
    
    **NOTE**: You can use the attributes **sf-selected-item** and **sf-selected-item-id** to access the selected value. 
If multiple selection of items is enabled, you must use  **sf-selected-items** and **sf-selected-ids**. For more information on multiple selection of items, see [Using a multiple items selector](Use-a-multiple-content-item-selector).  