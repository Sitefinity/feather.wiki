A new helper method for MVC views was introduced: Url.WidgetContent. It resolves URLs similar to the way that Url.Content resolves URLs.

For the following cases it will have the same output as Url.Content:
```HTML
<script src='@Url.WidgetContent("~/Mvc/Scripts/Angular/angular-route.js")'></script>
```
```HTML
<script src='@Url.WidgetContent("/Mvc/Scripts/Angular/angular-route.js")'></script>
```
```HTML
<script src='@Url.WidgetContent("http://www.sitefinity.com")'></script>
```

Use Url.WidgetContent to refer widget resources by not having "~/" or "/" in the beginning of the URL.
```HTML
<script src='@Url.WidgetContent("Mvc/Scripts/Angular/angular-route.js")'></script>
```

Referencing resources with this method will enable the application to try and get the resource first from the root application path and then from the current widget's assembly as an embedded resource.

When used inside a widget designer view the resource will be first requested as it was referred from the edited widget and if not found there then it will be requested from the designer's resources.