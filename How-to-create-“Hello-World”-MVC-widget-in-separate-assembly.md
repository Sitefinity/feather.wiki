Now you have the ability to create custom widgets in a separate assembly. This can be achieved by executing the following steps:
* Create new class library which will contain your new widget.
* Reference the following assemblies in it
  *  System.Web
  *  Telerik.Sitefinity
  *  Telerik.Sitefinity.Frontend 
* Add the following line in the AssemblyInfo.cs file of the new class library
```CSharp
using Telerik.Sitefinity.Frontend.Mvc.Infrastructure.Controllers.Attributes;
[assembly: ControllerContainer] 
```
* Add a reference to the new class library in your application.
* Create an Mvc folder structure in the class library with the following code:
  *  In the Controllers folder

```CSharp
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

```

  *  In the Models folder:

```CSharp

    public class MessageWidgetModel
    {
        /// <summary>
        /// Gets or sets the message.
        /// </summary>
        public string Message { get; set; }
    }

```
 
  *  In the Views folder create a subfolder named "MessageWidget" and place the following code in the view named "Default":

```CSharp

@model CustomWidget.Mvc.Models.MessageWidgetModel

<h1>
    @Html.Raw(Model.Message)
</h1>

```