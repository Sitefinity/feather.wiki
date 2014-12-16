In many cases you may need to filter content items by the date and time when they are Published. This tutorial demonstrates how to add a timespan selector in a MVC widget designer's view. For more detailed information on selectors in MVC Feather, see the basic principles of [using a content selector](https://github.com/Sitefinity/feather/wiki/Use-a-single-content-item-selector).

The image below shows a timespan selector in the designer of the News widget:
![DateTime selector](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/dateTimeSelector.JPG)

### Adding a Timespan selector

1. In your **DesignerView._YourView_.json** file you have to add a **scripts** array. The content of the file should be similar to:

    ```json
{
  "priority": 1,
  "scripts": [
	"Mvc/Scripts/Angular/angular-resource.min.js",
	"client-components/selectors/common/sf-services.js",
	"client-components/selectors/common/sf-selectors.js",
	"client-components/selectors/date-time/sf-date-time-picker.js",
        "client-components/selectors/date-time/sf-timespan-selector.js
    ]
}
    ```
2. In your designerview-_yourview_.js place the following snippet right before the definition of your custom view controller:

    ```js
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfSelectors');
    ```
3. In your **DesignerView._YourView_.cshtml** place the following tag somewhere in the html:

    ```html
<sf-timespan-selector sf-selected-item="selectedItem"></sf-timespan-selector>
    ```

You can use **sf-selected-item** attribute to access the selected value. The values of the attributes are scope properties that you must have added in your widgets controller:

 <pre lang="c#"><code>

public string SelectedItem
{
    get;
    set;
}
</code></pre>

According to your preferences you could filter the items based on three different scenarios:

* Any time:

When chosen, returns all the content items that are public no matter when.

![Any time](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/dateTimeSelector.JPG)

* Period to now:

Filters content items that are published till a time period.

![Time period](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/TimeToNow.JPG)

* Custom range:

Filters content items that are published between a custom specified start and end dates.

![Custom range](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/customRange.JPG)

The returned value is an object of type timeSpanItem() with the following properties: 

```js
var timeSpanItem = function () {
this.periodType = 'anyTime';
this.fromDate = null;
this.toDate = null;
this.timeSpanValue = 1;
this.timeSpanInterval = 'weeks';
this.displayText = '';
};
```

**periodType** - represents one of the three possible scenarios: "anyTime", "periodToNow" and "customRange".

**fromDate** - when the periodType is set to "customRange" this returns a Date() value of the from date. The default value is null.

**fromDate** - when the periodType is set to "customRange" this returns a Date() value of the to date. The default value is null.

**timeSpanValue** - when the periodType is set to "periodToNow", this value represents the number of days, weeks months or years. The default value is 1.

**timeSpanInterval** - when the periodType is set to "periodToNow", this value represents period in days, weeks months or years. The default value is 'weeks'.

**displayText** - returns the result when the Done selected button is clicked in string. The default value is empty string.

The image below shows displayText "Last 2 weeks":

![Display selected text](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/dateTimeSelectorDisplayText.JPG)

