The default designer of widgets that are created with Feather contains one view for editing widget properties. It also plugs custom views automatically by following a convention.

To create a new view for your widget you would need to put the template of the view in with the following filename:

    ~/Mvc/Views/[WidgetName]/DesignerView.[ViewName].cshtml

Note: File extensions of any view engine are allowed.

The widget designer is an AngularJs module and each view has a controller. By default all properties of the server controller are bound to $scope.Properties on the AngularJs controller. This allows you to bind properties of the widget directly in your designer view template without writing any additional code.

Here is how a binding to a property named "Message" of the widget is accomplished:

    <input ng-model="Properties.Message.PropertyValue" type="text" />
