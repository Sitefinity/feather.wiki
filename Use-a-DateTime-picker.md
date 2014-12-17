By default DateTime picker is used by the timespan selector. For more information, see [Use a timespan selector](https://github.com/Sitefinity/feather/wiki/Use-a-TimeSpan--selector). However you could also use the DateTime picker in your own selector. The following tutorial explains the main properties of the DateTime picker and how to use it.

![DateTime picker](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/datetimePicker.JPG)

### Adding a DateTime picker

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/date-time/sf-date-time-picker.js"
    ]
}
    ```

3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-date-time-picker ng-model="startDate" sf-show-meridian="true" sf-hour-step="3" sf-minute-step="5"></sf-date-time-picker >
    ```

The DateTime picker has the following properties which you could set via attributes:

**ng-model** - The Date object that provides the time state. The value of the attribute is a scope property that you must have added in your widgets controller:

 <pre lang="c#"><code>
public string StartDate
{
    get;
    set;
}
</code></pre>

Then add the following code in the designer's controller:

 <pre lang="javascript"><code>
$scope.$watch('properties.StartDate.PropertyValue', function (newValue, oldValue) {
    if (newValue) {
        $scope.startDate = new Date(newValue);
    }
}, true);

$scope.$watch('startDate', function (newValue, oldValue) {
    if (newValue) {
        $scope.properties.StartDate.PropertyValue = newValue.toUTCString();
    }
}, true);
</code></pre>

**sf-show-meridian** - Whether to display 12H or 24H mode. The default value is true. 

**sf-hour-step** - Step used for values displayed in hours drop-down. The default value is 1.

**sf-minute-step** - Step used for values displayed in minutes drop-down. The default value is 10.
