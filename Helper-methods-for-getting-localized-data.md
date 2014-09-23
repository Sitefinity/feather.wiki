The MVC widgets in Feather provide full support for localization and allows you to configure the localizable resources through resource files. In order to localize the data for MVC widget follow these steps:

1.	Create resource file per widget just as explained [here]( http://www.sitefinity.com/documentation/documentationarticles/developers-guide/how-to/how-to-create-a-jobs-module/localization ).

2.	Register the created class for the widget while creating the controller:

   ```CSharp

   [Localization(typeof(NewsWidgetResources))]
   public class NewsController : Controller

   ```

3.	Use the following Html helper in the views for the localizable resource data:

   ```CSharp
   @using Telerik.Sitefinity.Frontend.Mvc.Helpers;

   @Html.Resource("ByTitleZA")

   ```

When using the _Resource_ Html helper inside widget views or designer, Feather will automatically resolve the resource with the provided name from the class registered in step 2.
