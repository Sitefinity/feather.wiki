###Prerequisites

- Ninject - To bind a new implementation for the navigation model you will need Ninject installed on your web application project. Check if you have a reference to Ninject. Otherwise you can install it using the Package Manager console by typing:
```
   Install-Package Ninject
```

###Implementing the custom model
First lets create a new view model that will represent a page node. It should inherit from the default one in order to be usable in the same manner. Lets have an additional property for it: _Description_
```csharp
    public class CustomNodeViewModel : NodeViewModel
    {
        public CustomNodeViewModel() : base()
        {
            this.description = this.GetDescription();
        }

        public CustomNodeViewModel(SiteMapNode node, string url, string target, bool isCurrentlyOpened, bool hasChildOpen)
            : base(node, url, target, isCurrentlyOpened, hasChildOpen)
        {
            this.description = this.GetDescription();
        }

        public string Description
        { 
            get
            {
                return this.description;
            }
        }

        private string GetDescription()
        {
            var pageNode = this.OriginalSiteMapNode as PageSiteNode;
            if (pageNode != null)
            {
                return pageNode.Description ?? string.Empty;
            }
            else
            {
                return string.Empty;
            }
        }

        private readonly string description;
    }
``` 

This view model will extract the _Description_ from page nodes.

Now we need a new model that is aware of the custom view model. The new navigation model may inherit from the default one and it should expose the same constructors:
```csharp
    public class CustomNavigationModel : NavigationModel
    {
        public CustomNavigationModel()
            : base()
        {
        }

        public CustomNavigationModel(PageSelectionMode selectionMode, Guid selectedPageId, SelectedPageModel[] selectedPages, int? levelsToInclude, bool showParentPage, string cssClass, bool openExternalPageInNewTab)
            : base(selectionMode, selectedPageId, selectedPages, levelsToInclude, showParentPage, cssClass, openExternalPageInNewTab)
        {
        }
		
		// Other overrides here...
	}	
``` 

It should override the _InstantiateNodeViewModel_ method and its overloads:
```csharp
    protected override NodeViewModel InstantiateNodeViewModel(SiteMapNode node)
    {
        bool isSelectedPage = this.CurrentSiteMapNode != null && this.CurrentSiteMapNode.Key == node.Key;
        string url = this.ResolveUrl(node);
        string target = this.GetLinkTarget(node);
        var hasSelectedChild = this.CurrentSiteMapNode != null && this.CurrentSiteMapNode.IsDescendantOf(node);

        return new CustomNodeViewModel(node, url, target, isSelectedPage, hasSelectedChild);
    }

    protected override NodeViewModel InstantiateNodeViewModel(string url, string target)
    {
        return new CustomNodeViewModel(null, url, target, false, false);
    }
```

###Modify the view to use the new view model

Lets use _NavigationView.Tabs_ as a starting point. Now wherever the nodes are being enumerated make sure to specify the new view model class and print the node's _Description_:
```html
	@foreach(CustomNodeViewModel node in nodes)
    {
        <li class="@GetClass(node)">
            <a href="@node.Url" target="@node.LinkTarget">@node.Title</a><span>@node.Description</span>
        </li>
    }
```

###Rebinding the model to the new implementation

Now the only thing that is left is to replace the original implementation of the Navigation widget model with the new one. This can be done on _Bootstrapper.Initialized_ event. Place this code in your _Global.asax_ file:
```csharp
    protected void Application_Start(object sender, EventArgs e)
    {
        Bootstrapper.Initialized += this.Bootstrapper_Initialized;
    }

    private void Bootstrapper_Initialized(object sender, Telerik.Sitefinity.Data.ExecutedEventArgs e)
    {
        if (e.CommandName == "Bootstrapped")
        {
            FrontendModule.Current.DependencyResolver.Rebind<INavigationModel>().To<CustomNavigationModel>();
        }
    }
```