When you create a new Mvc widget Feather will automatically add a property editor for it. This way you can easy modify its property values while editing a page.

Feather creates this property editor for you based on the public properties that you have in your widget controller. 
Still you can customize how Feather displays the properties in the editor by using the following attributes depending on your preferences:

•	BrowsableAttribute

If you add this attribute to a property of the widget it won’t be displayed in the property editor:

```CSharp
[Browsable(false)]
IList<NodeViewModel> Nodes { get; }
```

•	DisplayNameAttribute

If you add this attribute to a property of the widget its title will be displayed according to the specified value:

```CSharp
[DisplayName("Css class")]
string CssClass { set; get; } 
```

•	TypeConverterAttribute

You can add this attribute to a property to specify whether a complex property should be displayed in depth. For example if you add this attribute to a model property it will be displayed like this: 

```CSharp
[TypeConverter(typeof(ExpandableObjectConverter))]
public INavigationModel Model { set; get; }
```
![expandable property](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/DesignerFirstLevel.png)![child properties](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/designerSecondLevel.png)