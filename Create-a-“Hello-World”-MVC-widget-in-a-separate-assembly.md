With Feather you can take advantage from a set of new MVC based widgets apart from Sitefinity built-in widgets. These widgets differ from the standard Sitefinity widgets by their design and functionality. These widgets come with new property editors based on the [Bootstrap](http://getbootstrap.com/) framework and [AngularJS](https://angularjs.org/). For the UI of these widgets Feather provides predefined packages based on various frontend frameworks, which gives a rich assortment of built-in styling options for your website. For more information see [Feather resource packages](https://github.com/Sitefinity/feather-packages).
Here you can find more information about available Feather widgets. 

https://github.com/Sitefinity/feather-widgets 

The following tutorial guides you through the steps of creating a new Feather MVC widget. 

For more information about ASP.NET MVC, see [here](http://www.sitefinity.com/documentation/documentationarticles/developers-guide/sitefinity-essentials/what-is-asp.net-mvc). 

## Create the project

1.	In Visual Studio, open your SitefinityWebApp.
1.	Save the solution file if needed.
1.	From the context menu of the solution, click _Add » New Project…_
1.	In the left pane, select _Visual C# » Windows_.
1.	Click Class Library and name it **MyFirstMvcWidget**.
1.	Inside the created class library, delete the class that is automatically created by Visual Studio.

Next, you create the folder structure in the project.

### Create the folder structure

Add a _Mvc_ folder on the root level of the new class library and create folders for the _Controllers_, _Models_, and _Views_. 

The following picture illustrates the folder structure you need to create inside your project for your MVC widget:
 
![Folder Structure](Documentation/Images/MvcFolderStructure.png)

## Add assembly references

You must reference in your project the following assemblies:
* **System.Web**
* **System.Web.Mvc**
* **Telerik.Sitefinity**
* **Telerik.Sitefinity.Frontend**

## Create a custom model, controller, and view

1.	In Visual Studio, open the **MyFirstMvcWidget** class library and expand the **Properties** node.  
1.	Open the **AssemblyInfo.cs** file and add the following code line:

```csharp
using Telerik.Sitefinity.Frontend.Mvc.Infrastructure.Controllers.Attributes;
[assembly: ControllerContainer] 
```
        


The process of creating a controller, view, and a model is almost identical to the one you follow in a regular ASP.NET MVC project. For more information about  ASP.NET MVC, see:
* [Controllers](http://msdn.microsoft.com/en-us/library/dd410269%28VS.98%29.aspx)
* [Views](http://www.asp.net/web-pages/tutorials/basics/2-introduction-to-asp-net-web-programming-using-the-razor-syntax)

The following sections describe in detail how you create the controller, view, and model in a separate assembly.

### Create the custom model

The model represents the data your application works with.

For more information about the model, read the “Data” section on the ASP.NET MVC site:

http://www.asp.net/mvc/overview/models-(data)

In this example, you  will use plain C# classes for the model. Classes are not persisted it in storage, as that falls out of the scope of this MVC tutorial.

1.	To create the custom model: In Visual Studio, create new class named **MessageWidgetModel** inside the _Models_ folder.

1.	Open the **MessageWidgetModel.cs** file and paste the following code:

```csharp
namespace MyFirstMvcWidget.Mvc.Models
{
    public class MessageWidgetModel
    {
        /// <summary>
        /// Gets or sets the message.
        /// </summary>
        public string Message { get; set; }
    }
}
```
### Create the controller

1.	In Visual Studio, create new class named MessageWidgetController inside the _Controllers_ folder. 
1.	Open the **MessageWidgetController.cs** file and paste the following code:

```csharp
namespace MyFirstMvcWidget.Mvc.Controllers
{
    [ControllerToolboxItem(Name = "MessageWidget", Title = "MessageWidget", SectionName = "MvcWidgets")]
    public class MessageWidgetController : Controller
    {
        /// <summary>
        /// Gets or sets the message.
        /// </summary>
        [Category("String Properties")]
        public string Message { get; set; }

        /// <summary>
        /// This is the default Action.
        /// </summary>
        public ActionResult Index()
        {
            var model = new MessageWidgetModel();
            if (string.IsNullOrEmpty(this.Message))
            {
                model.Message = "Hello, World!";
            }
            else
            {
                model.Message = this.Message;
            }

            return View("Default", model);
        }
    }
}
```
As any other MVC controller, your controller must inherit the **System.Web.Mvc.Controller** class. You add an **Index** method that returns an object of type **ActionResult**. As a rule of thumb, the **Index** action returns a list of items from the model. Since you created a custom model in the previous step, so now you modify the code of the **Index** action to populate the **Message** of the **Model**.

### Create the view

Now you can implement the view that shows the message from the model, populated in the controller.

1.	In Visual Studio, create new file named Default.cshtml under _Mvc/Views/MessageWidget_ folder.
1.	In the Properties section, mark the view as an _Embedded Resource_.
1.	Paste the following code in the file:

```html
@model MyFirstMvcWidget.Mvc.Models.MessageWidgetModel

<h1>
    @Html.Raw(Model.Message)
</h1>
```
The **Raw** helper method is introduced in MVC 3 and it helps to output any HTML without encoding it.

Please note that the razor syntax highlighting and intellisense in Visual Studio do not work in the external project. See [Issue #1804](https://github.com/Sitefinity/feather/issues/1804#issuecomment-104561981)

## Add the widget in Sitefinity

1.	Build the project that contains the new widget.
1.	Add a reference to the **MyFirstMvcWidget** assembly in the _SitefinityWebApp_ project. The widget is automatically registered in Sitefinity Toolbox.

Now you can drag and drop the widget from the _MvcWidgets_ section in the Toolbox on any page.