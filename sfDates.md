_Pre-release documentation_

# sfDates

*sfDates* provides AngularJS filters for date and time objects.

**Module name**: sfDates

**JavaScript file**: /Core/sf-dates.js

**Members**:

* [toWcfDate] (#towcfdate-)
* [fromWcfDate] (#fromwcfdate-)
* [smartDateString] (#smartdatestring-)

### toWcfDate <a id="to-wcf-date"></a>

Converts a JavaScript date object to WCF ([Windows Communication Foundation](http://msdn.microsoft.com/en-us/library/dd456779(v=vs.110).aspx)) date string, similar to this format: `/Date(1372252162657+0200)/`. You can use this filter when you need to communicate with a WCF based service and send JSON data to it.

**In HTML Template Binding**

```JavaScript
{{ js_date_expression | toWcfDate }}
```

**In JavaScript**

```JavaScript
var jsDate = new Date();
var wcfDateString = $filter('toWcfDate')(jsDate);
```

### fromWcfDate <a id="from-wcf-date"></a>

Converts the WCF ([Windows Communication Foundation](http://msdn.microsoft.com/en-us/library/dd456779(v=vs.110).aspx)) date string to JavaScript date. The WCF will serialize dates similar to this format `/Date(1372252162657+0200)/`. To convert such string to a JavaScript date, use this filter.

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

smartDateString formats the JavaScript Date object in a contextual way. The formatting of the date and time depends on how far in the past, from now, date is:

* Seconds ago, less than a minute = **A few seconds ago**
* Minutes ago, less than an hour = **5 minutes ago**
* Hours ago, less than a day = **8 hours ago**
* A day ago, less than two days = **Yesterday**
* More than two days ago, but in the current calendar year = **23 August**
* Date in the past, not in the current calendar year = **25 August 2012**

**In HTML Template Binding**

```JavaScript
{{ jsDate | smartDateString }}
```

**In JavaScript**

```JavaScript
var jsDate = new Date()
var smartString = $filter('smartString')(jsDate);
```