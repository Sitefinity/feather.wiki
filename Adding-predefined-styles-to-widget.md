Angular designers of the Feather widgets provide user with the option to choose a style for the widget from predefine collection of styles. This way the user can change the appearance of the widget by choosing a value in the designer without checking external documentation with the available styles for the widget.
In order to enable this functionality frontend developer can register all available styles for the widget to the designer (for example in _designerview-simple.js_) following this format:

```JavaScript

angular.module('designer').value('cssClasses', {
        'DetailPage': [
            { 'value': 'blue', 'title': 'Blue box' },
            { 'value': 'red', 'title': 'Red box' }
        ],
        'NewsList': [
           { 'value': 'green', 'title': 'Green box' }
        ]
    });

```

Where 

_value_ is the name of your CSS class; 

_title_ is the title for the class that will appear in the dropdown in the widget designer; 

Css styles are grouped by the name of the view where they style can be applied. For example you may have different set of styles for the view named _DetailPage_ and for _NewsList_.

Notice that when the user select value from this dropdown, a class with the same name will be applied to the upper element defined in the particular widget view. In case you want to apply this style to another element you can edit the template for this view and move the style binding to it:

```HTML
<div class="@Model.CssClass">
```
