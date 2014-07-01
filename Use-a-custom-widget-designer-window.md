When you open a widget designer or click on a command inside a RadDock, by default the designer or command window are displayed in as RadWindow. With Feather, you can use a new, lighter JavaScript-based window. By default, widget designers use a [Bootstrap](https://github.com/Sitefinity/feather-packages/tree/master/Bootstrap) window. However, you can customize the windows and you can have a different user interface control to wrap the designer.

This is possible because a Feather’s script handles the logic for rendering the content of the designer (including the designer script). The script puts the content inside the body of the page, so that the content is displayed upon clicking Edit. Once you create your custom widget designer window it is important to trigger modalDialogClosed event when the dialog is closed, so the markup of the dialog could be removed from your page.

**NOTE**: Use $telerik.$ instead of just $ (or jQuery global variable) while you trigger the modalDialogClosed event because third party widget designers might load another jQuery instance and replace the global variables, making the trigger useless (since the binding was on the previous jQuery instance).

To customize the widget designer window of a _ContentBlock_ Feather widget to use a Kendo window:

1. In Visual Studio, open your Sitefinity project.

1. Navigate to Mvc -> Views folder and create a new folder. Name the folder _ContentBlock_.

1. In the _ContentBlock_ folder, add a new file and name it **Designer.cshtml**.

1. Add the following code in the content of the file.
    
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

1. Save the file and build the solution.

1. Open your Sitefinity project in a browser.

1. Navigate to Pages and create new page.

1. Expand the _MvcWidgets_ section and drag and drop the _ContentBlock_ widget.

Click _Edit_ to open the widget designer.

As a result, you can see the new Kendo window of the widget designer. 