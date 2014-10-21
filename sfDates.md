_Pre-release documentation_

# sfDates

*sfDates* provides AngularJS filters for date and time objects.

**Module name**: sfDates

**JavaScript file**: /Core/sf-dates.js

**Members**:

* [toWcfDate] (#to-wcf-date)
* [fromWcfDate] (#from-wcf-date)
* [smartDateString] (#smart-date-string)

### toWcfDate <a id="to-wcf-date"></a>

### fromWcfDate <a id="from-wcf-date"></a>

Converts the WCF ([Windows Communication Foundation](http://msdn.microsoft.com/en-us/library/dd456779(v=vs.110).aspx)) date string to JavaScript date. The WCF will serialize dates similar to this format ```/Date(1372252162657+0200)/```. To convert such string to a JavaScript date, use this filter.

**In HTML Template Binding**

```JavaScript
{{ wcf_date_expression | fromWcfDate }}
```

**In JavaScript**

```JavaScript
var wcfDateString = '/Date(1372252162657+0200)/';
var jsDate = $filter('fromWcfDate')(wcfDateString);
```

### smartDateString <a id="smartDateString"></a>


