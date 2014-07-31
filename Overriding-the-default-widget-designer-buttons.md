All widget designer views share the footer of the designer window where "Save" and "Cancel" buttons are placed. This article will show you how to put your own markup instead of the default dialog footer.

The `designer` angular module defines a directive called `section`. You will have it available in your designer views since the designer module is always loaded. Add attribute `section="modal-footer"` to a template markup and the directive will compile that template and replace the default footer.

    <script type="text/ng-template" section="modal-footer">
        <button class="btn btn-primary" ng-click="save()">Save</button>
        <a class="btn btn-link" data-dismiss="modal" ng-click="cancel()">Cancel</a>
    </script>

This template will be compiled in the context of the `$scope` of the current view's controller. `cancel()` and `save()` functions are defined in the dialog controller's scope which is parent of the view's scope so you will have them available in the view.

_Note: When you override the buttons in one view, the footer will remain with this markup until another view overrides it (the default markup is not restored when switching views)._