We have introduced the possibility to provide custom set of commands that will be displayed in the context menu next to the widget inside the ZoneEditor. The commands in the context menu could be customized depending on the current widget and its current state. For example shared content block could render different commands than unshared one. 

In order to provide custom set of commands for a widget, this widget should inherit the IHasEditCommands interface. Then the Commands collection could be inserted with a custom set depending on the user requirements. By default the collection is empty. If the widget doesn’t inherit the IHasEditCommands the default commands will be displayed (“delete”, “duplicate”, “permissions”).

In order to add some of the default commands the following records should be inserted:

* For delete:

```CSharp
this.Commands.Add(new WidgetMenuItem() { 
    Text = Res.Get<Labels>("Delete", Res.CurrentBackendCulture), 
    CommandName = "beforedelete", 
    CssClass = "sfDeleteItm" 
});
```

* For duplicate:
```CSharp
this.Commands.Add(new WidgetMenuItem() { 
    Text = Res.Get<Labels>("Duplicate", Res.CurrentBackendCulture), 
    CommandName = "duplicate", 
    CssClass = "sfDuplicateItm" 
});
```
* For permissions:
```CSharp
this.Commands.Add(new WidgetMenuItem() {
    Text = Res.Get<Labels>("Permissions", Res.CurrentBackendCulture), 
    CommandName = "permissions", 
    CssClass = "sfPermItm" 
});
```
To specify custom command pointing to Mvc action the CommandName property should be left empty and instead the ActionUrl should be specified:
```CSharp
this.Commands.Add(new WidgetMenuItem() { 
    Text = "Share", 
    ActionUrl = shareActionLink, 
    NeedsModal = true 
});
```