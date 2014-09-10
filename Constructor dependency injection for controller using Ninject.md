One of the most common patterns in ASP.NET MVC is the Dependency Injection (DI) Design Pattern. 

The advantages of using Dependency Injection pattern are the following:

* Reduces class coupling

* Increases code reusing

* Improves code maintainability

* Improves application testing

In the following article you will learn how to use the Dependency Injection pattern and inject a controller. We are going to create custom Feather wigdet for Dynamic type Author. For more information on creating custom widgets, see [this article](https://github.com/Sitefinity/feather/wiki/Create-a-%E2%80%9CHello-World%E2%80%9D-MVC-widget-in-a-separate-assembly). For more inforation on creating dynamic types in Sitefinity, see [this article](http://www.sitefinity.com/documentation/documentationarticles/dynamic-content-types).

**1. Implement the View Model**

View Models hold the presentation layer. Those are just pure containers for properties and does not hold any business logic. In the sample below we are going to create View Model for author with the following properties: Name, JobTitle, Bio:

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
```


**2.Implement service layers**

The service layer holds the domain model logic and works with the Sitefinity managers. The services might also have business logic as well – depending on level of the separation of concerns you want to achieve. 

The following sample creates new interface IAuthorsService with two methods for the List and Detail Views of the widget. :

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

Now you have to create the AuthorsService class which will hold the methods logic:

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

**3.Implement the Controller** 

Services need to be included in the controller to separate the logic from the data access. The services will create a new dependence in the controller constructor, which will be resolved using Dependency Injection with the help of Ninject.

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

Note that the AuthorsController receives an IAuthorService type parameter, which is essential to perform service calls inside the class. However, AuthorsController does not implement the default constructor (with no parameters) that any controller must have to work with ASP.NET MVC. If you drag the widget on a Sitefinity page a view it in front-end, you will receive: "_No paremeterless contructor defined for this object_" error.

As a resolution you need to inject the controller by creating custom controller factory.

**4.Create custom controller factory **

In ASP.NET MVC you will have to inherit the DefaultControllerFactory. However in Feather you need to inherit the FrontendControllerFactory and create new private field of type IKernel (part of the Ninject assembly). Please follow the sample below:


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

        /// <summary>
        /// Adds the bindings.
        /// </summary>
        private void AddBindings()
        {
            ninjectKernel.Bind<IAuthorsService>().To<AuthorsService>();
        }
}

```

Once you created the custom factory, you need to register it in Sitefinity so that it can be used by Feather. 

**5.Register custom controller factory in Sitefinity**

You need to create new Global.asax global class in your SitefinityWebApp. Later you must subscribe to the SystemManager-s ApplicationStart event. Here's the code to register your custom controller factory:


```
public class Global : System.Web.HttpApplication
    {
        protected void Application_Start(object sender, EventArgs e)
        {
            SystemManager.ApplicationStart += SystemManager_ApplicationStart;
        }

        void SystemManager_ApplicationStart(object sender, EventArgs e)
        {
            ObjectFactory.Container.RegisterType<ISitefinityControllerFactory, NinjectControllerFactory>(new ContainerControlledLifetimeManager());
            var factory = ObjectFactory.Resolve<ISitefinityControllerFactory>();
            ControllerBuilder.Current.SetControllerFactory(factory);
        }
    }

```

**NOTE**: You need to restart your application.

With this step you successfully added a dependency injection for the controller of the Feather custom widget. 
From now on you can continue working on the actions of the controller and implementing your views.