The default widget designers use Bootstrap window. You can have a different UI control to wrap the designer by overriding the designer. 

In the Views folder of your widget put a file named Master.Designer.cshtml. Here is how the template would look with a Kendo Window:

```HTML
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

A script in the Zone Editor will get the content of the designer (including the script) and then put it inside the body of the page when "Edit" is clicked. It is important to trigger "modalDialogClosed" so that the script that added the markup can know it can delete it.

We use $telerik.$ instead of just $ (or `jQuery` global variable) because 3rd party widget designers might load another jQuery instance and replace the global variables making the trigger useless (since the binding was on the previous jQuery instance).