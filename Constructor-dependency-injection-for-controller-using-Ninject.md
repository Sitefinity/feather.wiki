One of the most common patterns in programming is the Inversion of Control (IoC) design pattern that you can also use with ASP.NET MVC. 

The advantages of using the IoC design pattern are the following:

* Reduces class coupling

* Increases code reusing

* Improves code maintainability

* Improves application testing

In the following article you will learn how to use the Dependency Injection over the constructor of the controller. You will create a custom Feather wigdet for the Author dynamic type. For more information about creating custom widgets, see [Create a Hello World MVC widget in a separate assembly](https://github.com/Sitefinity/feather/wiki/Create-a-%E2%80%9CHello-World%E2%80%9D-MVC-widget-in-a-separate-assembly). For more inforation about creating dynamic types in Sitefinity, see [Dynamic content types](http://www.sitefinity.com/documentation/documentationarticles/dynamic-content-types).

**1. Implement the View model**

*View* models hold the presentation layer and are pure containers for properties. View models do not hold any business logic. The following code sample demonstrates how to create a *View* model for an author with properties *Name*, *JobTitle*, and *Bio*:

```
public class AuthorViewModel
    {
        /// <summary>
        /// Gets or sets the name.
        /// </summary>
        /// <value>
        /// The name.
        /// </value>
        public string Name { get; set; }

        /// <summary>
        /// Gets or sets the job title.
        /// </summary>
        /// <value>
        /// The job title.
        /// </value>
        public string JobTitle { get; set; }

        /// <summary>
        /// Gets or sets the bio.
        /// </summary>
        /// <value>
        /// The bio.
        /// </value>
        public string Bio { get; set; }
    }
```


**2.Implement the service layers**

The service layer holds the domain model logic and works with the Sitefinity managers. The services might also have business logic depending on the level of the "separation of concerns" you want to achieve. For more information, see [Key principles on software architecture](http://msdn.microsoft.com/en-us/library/ee658124.aspx).

The following code sample demonstrates how to create a new interface **IAuthorsService** that has two methods for the *List* and *Details* views of the widget:

```
public interface IAuthorsService
    {
        /// <summary>
        /// Gets the authors.
        /// </summary>
        /// <returns></returns>
        IList<AuthorViewModel> GetAuthors();

        /// <summary>
        /// Gets the author.
        /// </summary>
        /// <param name="item">The item.</param>
        /// <returns></returns>
        AuthorViewModel GetAuthor(DynamicContent item);
    }

```

Next, you create the **AuthorsService** class which holds the methods' logic:

```
public class AuthorsService : IAuthorsService
    {   
        public AuthorViewModel GetAuthor(DynamicContent item)
        {
            AuthorViewModel author = new AuthorViewModel();
            author.Name = item.GetString("Name");
            author.JobTitle = item.GetString("JobTitle");
            author.Bio = item.GetString("Bio");};

            return author;
        }

        public IList<AuthorViewModel> GetAuthors()
        {
            IList<DynamicContent> authors = new List<DynamicContent>();
            authors = PopulateAuthors();

            return authors.Select(author => new AuthorViewModel()
                {
                    Name = author.GetString("Name"),
                    JobTitle = author.GetString("JobTitle"),
                    Bio = author.GetString("Bio")
                })
                .ToList();
        }

        private IList<DynamicContent> PopulateAuthors()
        {
            var manager = DynamicModuleManager.GetManager();
            var authors = manager.GetDataItems(authorType).Where(a => a.Status == ContentLifecycleStatus.Live);
            return authors.ToList();
        }
    }
    
```

**3.Implement the controller** 

Services need to be included in the controller to separate the logic from the data access. Thus, the services create a new dependence in the controller constructor, which is resolved using the *Dependency Injection* and the help of **Ninject**:

```
[ControllerToolboxItem(Name = "AuthorWidget", Title = "AuthorWidget", SectionName = "MvcWidgets")]
    public class AuthorsController : Controller, IUrlMappingController
    {
        #region Constructors

        public AuthorsController(IAuthorsService authorsModel)
        {
            this.model = authorsModel;
            this.model.DetailPageUrl = this.GetCurrentPageUrl() + "/Details";
        }
        
        #endregion

      //Your actions logic goes here
     }

```

Note that the **AuthorsController** constructor receives an **IAuthorService** type parameter, which you need to perform service calls inside the class. However, the **AuthorsController** class does not implement the default constructor (a constructor with no parameters) that any controller must have to work with ASP.NET MVC. Therefore, if you drag a widget implemented without a default constructore on a Sitefinity page and view it on the frontend, an error similar to the following will be displayed: "_No paremeterless contructor defined for this object_".

To display the widget correctly on the frontend, you need to inject the controller by creating a custom controller factory.

**4.Create a custom controller factory **

When you use the ASP.NET MVC technology, you must inherit the **DefaultControllerFactory** class. However, Feather requires you to inherit the **FrontendControllerFactory** and create a new private field of type **IKernel** (part of the **Ninject** assembly). The code sample below demonstrates how to do this:


```
 public class NinjectControllerFactory : FrontendControllerFactory
    {
        private IKernel ninjectKernel;

        /// <summary>
        /// Initializes a new instance of the <see cref="NinjectControllerFactory"/> class.
        /// </summary>
        public NinjectControllerFactory()
        {
            ninjectKernel = new StandardKernel();
            AddBindings();
        }

        protected override IController GetControllerInstance(System.Web.Routing.RequestContext requestContext, Type controllerType)
        {
            return (controllerType != null) ? null : (IController)ninjectKernel.Get(controllerType);
        }     
}

```

Next, you need to add bindings for the factory.

**5.Add bindings**

You need to create a new class similar to the default Feather widgets. The class is called **InterfaceMappings** and holds the bindings. Add the following code inside the class:

```

public class InterfaceMappings : NinjectModule
    {
        /// <summary>
        /// Loads the module into the kernel.
        /// </summary>
        public override void Load()
        {
            Bind<IAuthorsService>().To<AuthorsService>();
        }
    }

```

Once you create the custom factory, you need to register it in Sitefinity so that it can be used by Feather. 

**6.Register the custom controller factory in Sitefinity**

To register the controller, you create a new **Global.asax** global class in your *SitefinityWebApp*. You then must subscribe to the **Bootstrapper** class **Initialized** event. The following sample code demonstrates how to register your custom controller factory:


```
 public class Global : System.Web.HttpApplication
    {
        protected void Application_Start(object sender, EventArgs e)
        {
            Bootstrapper.Initialized += Bootstrapper_Initialized;
        }

        void Bootstrapper_Initialized(object sender, Telerik.Sitefinity.Data.ExecutedEventArgs e)
        {
            if (e.CommandName == "Bootstrapped")
            {
                ObjectFactory.Container.RegisterType<ISitefinityControllerFactory, NinjectControllerFactory>(new ContainerControlledLifetimeManager());
                var factory = ObjectFactory.Resolve<ISitefinityControllerFactory>();
                ControllerBuilder.Current.SetControllerFactory(factory);
            }
        }
    }

```

**NOTE**: You need to restart your application.

As a result, you add a dependency injection for the controller of the Feather custom widget. 
Thus, you can continue working on the actions of the controller and implementing your views.