Feather enables you to provide a custom set of commands that are displayed in the _More_ menu of a Feather widget while in edit mode. You can customize the commands in the More depending on the current widget and the widget’s current state. For example, a shared content block can render different commands than an unshared one.

You can customize all aspects of adding custom command, for example what type of window you open when you click an item, or a command, from the menu.

To provide a custom set of commands for a widget, the controller of the widget must implement the _IHasEditCommands_ interface. Thus, you can add to or replace the collection of commands with a custom set of commands depending on your requirements. By default, the command collection is empty. If the widget does not inherit the _IHasEditCommands_ interface, the default commands are displayed: _Delete_, _Duplicate_, and _Permissions_:

![Default widget commands](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/MoreActionsDefault.jpg)

### Add default commands

To add the default commands, insert the respective commands to the controller of the widget:
* Delete:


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
### Add custom commands

PREREQUISITES: You have completed the following procedures:
* Create a new Feather custom widget. For a reference you can check [Create Hello World MVC widget in a separate assembly](https://github.com/Sitefinity/feather/wiki/Create-a-%E2%80%9CHello-World%E2%80%9D-MVC-widget-in-a-separate-assembly)



In this example, you add custom command to a _Message_ Feather widget. To do this:

1. Open the _MessageWidgetController_ and implement the _IHasEditCommands_ interface:

        public class MessageWidgetController : Controller, IHasEditCommands

2. Add the following property: 

    ```CSharp
    public IList<WidgetMenuItem> Commands
    {
       get;set;
    }
    ```

3. Put the following method that creates a new CustomComand for the MessageWidget:

     ```CSharp
        protected virtual IList<WidgetMenuItem> InitializeCommands()
        {
            var packageManager = new PackageManager();
            var customActionLink =
                packageManager.EnhanceUrl(RouteHelper.ResolveUrl(string.Format(MessageWidgetController.ActionTemplate, "Default"), UrlResolveOptions.Rooted));
            
            var commandsList = new List<WidgetMenuItem>();
            commandsList.Add(new WidgetMenuItem() { Text = Res.Get<Labels>().Delete, CommandName = "beforedelete", CssClass = "sfDeleteItm" });
            commandsList.Add(new WidgetMenuItem() { Text = Res.Get<Labels>().Duplicate, CommandName = "duplicate", CssClass = "sfDuplicateItm" });
            commandsList.Add(new WidgetMenuItem() { Text = Res.Get<Labels>().Permissions, CommandName = "permissions", CssClass = "sfPermItm" });

            commandsList.Add(new WidgetMenuItem()
            {
                Text = "CustomCommand",
                ActionUrl = "Custom",
                NeedsModal = true
            });
            return commandsList;
        }

       internal const string ActionTemplate = "MyFirstMvcWidget/MessageWidget/{0}";
       ```

    The mentioned snippet also demonstrates how to add the default commands for _Delete_, _Duplicate_, and _Permissions_ with using the following code:

    ```CSharp

            commandsList.Add(new WidgetMenuItem() { Text = Res.Get<Labels>().Delete, CommandName = "beforedelete",      CssClass = "sfDeleteItm" });
            commandsList.Add(new WidgetMenuItem() { Text = Res.Get<Labels>().Duplicate, CommandName = "duplicate", CssClass = "sfDuplicateItm" });
            commandsList.Add(new WidgetMenuItem() { Text = Res.Get<Labels>().Permissions, CommandName = "permissions", CssClass = "sfPermItm" });
    ```

   _Otherwise default commands will not be added and you will see only the custom one that you created._


4. In the _Index_ action, call the method of the _MessageWidgetController_:

    ```CSharp
public ActionResult Index()
{
     this.Commands = this.InitializeCommands();
     . . . 
}
```

5. Create the new view that is opened when you select a command. 
   Navigate to _Mvc >> Views >> MessageWidget_ , add a new file named the file _Custom.cshtml_ and in Properties, mark it as an Embedded resource.

6. To open a [Kendo window](http://docs.telerik.com/kendo-ui/getting-started/web/window/overview) upon opening the new view, add the following code:

    ```Html
<div id="kendoWindow">
        <h1>Hello!</h1>
    </div>

    <script type="text/javascript">
        jQuery(document).ready(function () {
            var window = jQuery("#kendoWindow").kendoWindow({
                width: "600px",
                height: "200px",
                title: "Kendo Window!",
                actions: [
                    "Close"
                ],
                close: function () {
                    window.destroy();
                    if ($telerik && $telerik.$) {
                        $telerik.$(document).trigger("modalDialogClosed");
                    }
                }
            }).data("kendoWindow");
            window.center().open();
        });
    </script>
```

7. Open the _MessageWidgetController_ and register the view:
    
    ```CSharp
    public ActionResult Custom()
        {
            return View("Custom");
        }
     ```

8. Build the solution. 


As a result, you can see the new command in the _Message_ widget’s _More_ menu:

![Custom widget command](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/MoreActionsCustom.jpg)

For a more comprehensive example, see the _ContentBlockController_ class in the [feather-widgets public repository](https://github.com/Sitefinity/feather-widgets).