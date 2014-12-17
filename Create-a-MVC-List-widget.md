The following sample demonstrates how to create a simple MVC List widget based on the Feather UI framework. The List widget displays a list of items on the front-end and provides functionality for configurations via a customized designer. The goal of the current tutorial is to provide an overview on how to create a MVC widget in a separate assembly that uses custom designer.

###  Prerequisites
Before you begin make sure you [have Feather installed](https://github.com/Sitefinity/feather/wiki/Getting-Started) in your project.

### Installing the List widget
1. Clone the [feather-samples](https://github.com/Sitefinity/feather-samples) repository.
2. Build the **ListWidget** project. 
3. Reference the **ListWidget.dll** from your Sitefinity’s web application.

# Creating the List widget
Project Feather makes it possible to have MVC widgets that are stored in separate assemblies. In the following sample List widget will be created in a separate assembly. In order to do that you need to perform the following actions:
* Create a new class library named **ListWidget**.
* Install the **Telerik.Sitefinity.Feather.Core** NuGet package using the following command:

Install-Package Telerik.Sitefinity.Feather.Core

*NOTE*: Make sure that you have set the Feather package source as explained in [Feather prerequisites](https://github.com/Sitefinity/feather/wiki/Getting-Started#prerequisites)

* Modify the `AssemblyInfo.cs` of the **ListWidget** by adding the following snippet: 
<pre lang="c#"><code>using Telerik.Sitefinity.Frontend.Mvc.Infrastructure.Controllers.Attributes;
[assembly: ControllerContainer] </code></pre>
* Create a **MVC** folder, **MVC/Views** folder, **MVC/Views/List** folder, **MVC/Controllers** folder.
* Right-click on the ListWidget code library and add a new enum named **ListMode** and add its declaration:

<pre lang="c#"><code>
public enum ListMode
{
   Numbers,
   Bullets
}
</code></pre>

## Creating the Controller
Create a new class named `ListController` that derives from the` System.Web.Mvc.Controller` class and place it in the **MVC/Controllers** folder. Add the following properties to the `ListController `class:
<pre lang="c#"><code>
//gets or sets the title of list 
public string ListTitle
        {
            get
            {
                return this.listTitle;
            }

            set
            {
                this.listTitle = value;
            }
        }

//gets or sets the type of the list
public ListMode ListType { get; set; }

//gets or sets a serialized list items
 public string ListItems
        {
            get
            {
                return this.listItems;
            }

            set
            {
                this.listItems = value;
            }
        }

#region Private fields and constants

        /// <summary>
        /// The list title
        /// </summary>
        private string listTitle = "My list title";

        /// <summary>
        /// The list items
        /// </summary>
        private string listItems = "[\"First Item\", \"Second Item\", \"Third Item\"]";

        #endregion
</code></pre>

Now let’s create an Index action that passes the title of the list, the type of the list and list items to the Index view of the List widget. For the sake of the simplicity you could use the ViewBag property of the controller class in order to pass the required information to the view. A possible implementation would be as follows:
<pre lang="c#"><code>
public ActionResult Index()
{
   this.ViewBag.ListTitle = this.ListTitle;
   this.ViewBag.ListType = this.ListType;
   this.ViewBag.ListItems = this.DeserializeItems();

   return this.View();
}

private IList<string> DeserializeItems()
        {
            var serializer = new JavaScriptSerializer();
            IList<string> items = new List<string>();

            if (!string.IsNullOrEmpty(this.ListItems))
                items = serializer.Deserialize<IList<string>>(this.ListItems);

            return items;
        }
</code></pre>

Note: You need to add a reference to `System.Web.Extensions` assembly to resolve `JavaScriptSerializer`class.

Last but not least you should add `ControllerToolboxItem `attribute to the `ListController` class. This way Sitefinity will automatically add the List widget in the toolbox. Here is a sample usage of the `ControllerToolboxItem `attribute:
<pre lang="c#"><code>
[ControllerToolboxItem(Name = "SampleList", SectionName = "Feather samples", Title = "Sample List")]
</code></pre>

## Creating Views
At this phase you only need to create an Index view as this is the only view that is used by the `ListController`. In order to do that you must create a new Razor view named Index and to place it in the **MVC/Views/List** folder. Here is the implementation of the newly created Index view:

<pre lang="c#"><code>
&lt;div class="sfContentBlock"&gt;
    @{
        string openingTag;
        string closingTag;
        
        
        if (ViewBag.ListType == ListWidget.ListMode.Bullets)
        {
            openingTag = "&lt;ul&gt;";
            closingTag = "&lt;/ul&gt;";
        }
        else
        {
            openingTag = "&lt;ol&gt;";
            closingTag = "&lt;/ol&gt;";
        }
        
        &lt;h2&gt;
            @ViewBag.ListTitle
        &lt;/h2&gt;
        
        @Html.Raw(openingTag)

        foreach (var listItem in ViewBag.ListItems)
        {
            &lt;li&gt;@listItem&lt;/li&gt;
        }
    
        @Html.Raw(closingTag)
    }
&lt;/div&gt;
</code></pre>

*Note*: You can create a Razor view in a class library project by first choosing **HTML Page** from the **Add New Item** dialog, and then renaming the file to an extension of `.cshtml`.

Be sure to mark the view as an Embedded Resource in the file properties.

## Customizing the widget designer
Feather provides  widget designer created using ASP.NET MVC, AngularJS and Bootstrap framework. Once a MVC widget is registered in the toolbox and you press edit, Feather will automatically open for you the new MVC designer. This way you can edit the public properties of the widget though the designer without any additional configuration.
Aside from the default property editor view you can add your custom views inside the widget designer in order to show different editing options or more complex UI.
The current sample demonstrates how to modify the MVC designer by adding two additional views to it – the “Settings” view and the “Manage items” view. The “Settings” view provides options for customizing the visual appearance of the items on your page, while the “Manage items” view provides simple UI for adding and deleting items of the list.

### Adding a custom view
Customizing the outlook of the MVC designer that is associated with your custom widget does not require any specific configuration, but instead should be done by following a convention. In order to add a custom view to the MVC designer you should follow the rules below:
* The name of the custom view file should start with “DesignerView.”, i.e. **DesignerView.[ViewName].cshtml**
* The custom view file should be physically located in a Views directory that is related to your widget, i.e. in **Mvc/Views/[ControllerName]**
* The custom view file should be marked as embedded resource
This way Feather will automatically recognize the custom designer view and will generate a button for this view in the widget designer. 
Behind the scenes Feather creates an Angular controller for your custom designer view and populates its scope with all the properties of the widget that is associated with the MVC designer so inside your custom designer view you can bind html elements to the properties of the widget by simply using the *ng-model* attribute. For instance, in order to bind an input html element to a property of your widget, you should add the **ng-model** attribute to the input html element and to set the value of the ng-model attribute to be equal to **properties.[Your property name].PropertyValue**. This way you are taking advantage of the two way binding functionality that AngularJS provides.

### Creating "Settings" view
In order to create a “Settings” view for the List widget designer you should perform the following steps:
* Create a new Razor view named **DesignerView.Settings.cshtml**.
* Put the newly created file inside **Mvc/Views/List**.
* Mark the newly created file as embedded resource.

Place the following code in the **DesignerView.Settings.cshtm** in order to add ability to specify the title of the list widget via the “Settings” view:
~~~~~~
<label>List title</label>
<input id="list-title" ng-model="properties.ListTitle.PropertyValue" type="text" />
~~~~~~
Note that you can also easily modify properties of custom types. The following snippet adds UI elements through which you can control the value of the ListType property:
~~~~~~
<label class="radio">
    <input type="radio" ng-model="properties.ListType.PropertyValue" value="@ListWidget.ListMode.Numbers">
    Numbers
</label>
<label class="radio">
    <input type="radio" ng-model="properties.ListType.PropertyValue" value="@ListWidget.ListMode.Bullets">
    Bullets
</label>
~~~~~~
If you open the designer of the List widget you will notice that there is a new “Settings” button situated in the bottom right corner. You can click on it in order to load the “Settings” view of designer. As a result you’ve just created designer view for editing the properties of your widget without adding even single line of JavaScript.

### Creating "Manage items" view
Sometimes you need to implement a complex UI logic in the widget designer in order to meet specific business requirements. Feather provides an elegant way for building custom views that contain heavy client-side logic. Let’s create a “Manage Items” view that will contain a more complex client-side logic for manipulating the value of the ListItems property of the List widget. 
First you must create a new JavaScript file named 'designerview-manageitems.js' and place it in the **Mvc/Scripts/List** folder. Once you create the `designerview-manageitems.js` file you should define a custom Angular controller in it. By using Angular controllers you have a single place in which you should define the client-side business logic that is associated with your custom designer view. Note that in case you don’t provide a custom Angular controller, the default one will be used.  
The custom Angular controller should be named following a specific convention. The name of the controller should be equal to the concatenation of the name of the designer view associated with it and the “**Ctrl**” suffix. In this particular case you should name the controller **ManageItemsCtrl**.
You also need to register the **ManageItemsCtrl** controller in the ‘designer’ module and to specify that it the depends on the '$scope' and the 'propertyService'. While the ‘$scope’ is an object that refers to the application model and that is part of the Angular API, the ‘propertyService’ is custom Angular service created in Feather that respectively provide functionality for working with the properties of the widget.
The first thing that you need to implement in the custom **ManageItemsCtrl** controller is to retrieve the values of the widget properties and to populate them into the scope. In fact Feather executes exactly the same logic for you behind the scenes for the default designer views. The following code demonstrates how this can be achieved:

<pre lang="javascript"><code>  
designerModule.controller('ManageItemsCtrl', ['$scope', 'propertyService', function ($scope, propertyService) {
        $scope.feedback.showLoadingIndicator = true;

//Makes call to the controlPropertyService to get the properties for the widgets.
propertyService.get()
            .then(function (data) {
                if (data) {
                    $scope.properties = propertyService.toAssociativeArray(data.Items);
                    $scope.listItems = $.parseJSON($scope.properties.ListItems.PropertyValue);
                }
            },
            function (data) {
                $scope.feedback.showError = true;
                if (data)
                    $scope.feedback.errorMessage = data.Detail;
            })
            .finally(function () {
                $scope.feedback.showLoadingIndicator = false;
            });        
</code></pre>

In the scope of the **ManageItemsCtrl** we added two methods for managing the items:

<pre lang="javascript"><code> 
$scope.newListItem = "";

//Adds item to list.
$scope.addListItem = function () {
    $scope.listItems.push($scope.newListItem);
    $scope.properties.ListItems.PropertyValue = JSON.stringify($scope.listItems);
    $scope.newListItem = "";
};

//Deletes the selected item from the list.
$scope.deleteListItem = function (index) {
    $scope.listItems.splice(index, 1);
    $scope.properties.ListItems.PropertyValue = JSON.stringify($scope.listItems);
};
</code></pre>

Notice that in these functions we make sure to update the **$scope.properties.ListItems** depending of the action that the user takes. This way when the user clicks the “Save” button Feather will automatically save the updated values of the widget properties. In case user clicks the “Cancel” button Feather will discard the changes applied on **$scope.properties**.

### Change the default view of the designer
By default when you open the designer of a widget Feather automatically displays a default designer view. You can modify this behavior through a json config file. In general the json config file provides a way for configuring the behavior of the MVC designer (by specifying the default view for a designer) and also serves as a container for registering the client-side dependencies of the designer such as the required javascript files. 
Let’s specify the “ManageItems” view as the view that should be displayed when one opens the designer of the List widget. To do that you should create a **DesignerView.ManageItems.json** file, to place it in the **Mvc/Views/List** folder and specify it as Embedded resource. You could specify the default view for the designer by adding the following line:

~~~~~~
{
  "priority": 1
}
~~~~~~

Now you can build the project and test the result by dragging the List widget control from the toolbox of the page.