When Feather is installed Details and Index controller actions have a special meaning. Index action acts as Master in a Master/Detail scenario and Details should display one specific item based on the URL. All content in Sitefinity has UrlName. Some content data providers also define a specific URL format that dictates how URLs for the items are generated relative to the page where content widget is placed (for example news items have publication date placed before the UrlName segment of the URL). This article describes how to let Feather resolve the requested item in the most consistent way.

## Master

**Index** action with first parameter of type **int?** will be invoked when the current URL has one integer after the page URL. This is an exception to the default routing of the MVC widgets where you have to add a URL segment with the action name before its parameters. This route is intended to be used for paging.

```csharp
    public ActionResult Index(int? page)
    {
        ...
        
        return View(model);
    }
```


## Detail

**Details** action with first parameter of type that implements Telerik.Sitefinity.Model.**IDataItem** will be invoked when the URL of the page matches URL of an item of the specified type. 

```csharp
   public ActionResult Details(NewsItem newsItem)
   {
       return View(newsItem);
   }
```

The action above will be invoked when a News Item URL matches the current URL and Feather will pass that item as a parameter to the action. Optionally your action can have a second parameter **string redirectUrl**. Feather will pass the default URL of the item if the current URL is one of the additional URLs of the item and it is set to redirect to the default one.

For **dynamic modules** we can't infer what type of item to search for just by the parameter type. The action would look like this:

```csharp
    public class AuthorController : Controller
    {
      ...
      
      public ActionResult Details(DynamicContent author)
      {
          return View(author);
      }
      
      ....
    }
```

By convention Feather will search for dynamic content with the name of the controller. In this case - **Author**. _Namespace is disregarded and ambiguity is possible. In case of multiple Author dynamic content type the first active module is taken._