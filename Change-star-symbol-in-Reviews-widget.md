Following Feather convention for providing better control over the page markup, [Reviews widget](https://github.com/Sitefinity/feather-docs/wiki/Reviews-widget) allows you to change sybmol used for rating by simply editing the markup of the widget. To achieve this follow the walkthrough:

1. Find template that you are using for reviews widget:
    * In case you are using resource package they are located in *SitefinityWebApp/ResourcePackages/[__Package Name__]/MVC/Views/Reviews/* .
    * In case you are not basic your pages on pure MVC template from any package just copy the default widget templates inside the folder *SitefinityWebApp/Mvc/Views/Reviews/* . You will find default templates [here](https://github.com/Sitefinity/feather-widgets/tree/master/Telerik.Sitefinity.Frontend.Comments/Mvc/Views/Reviews).
2. Edit both *Reviews.[name].cshtml* and *ReviewsCount.[name].cshtml* : 
    * Find *div* with *data-sf-role="rating-template"* in both templaes and replace the symbol in the inner span with the markup that you want to use as rating symbol.

Here are few examples:

![stars](Documentation/Images/starSymbols1.JPG) - use symbol ````&#9733;```` - this is default

![music](Documentation/Images/musicSymbols1.JPG) - use symbol ````&#9834;````

![hearts](Documentation/Images/heartSymbol1.JPG) - use symbol ````&#9829;````