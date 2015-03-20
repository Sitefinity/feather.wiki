Each _Feather_ client-side component requires you to describe all scripts that it depends on, so you can use it. For example, if you want to use the *sf-image-selector* in your designer view, you need to describe the 26 scripts the selector depends on. For more information, see [Use-an-image-selector](Use-an-image-selector). 

_Feather_ enables you specify the component you rely on as a single alias, instead of having to describe all component's script dependencies. What you do is add just **one** dependency to the component. For example, you add a dependency to the **sf-image-selector** and as a result, your **DesignerView.YourView.json** has the following content:

```JSON
   {
      "priority": 1,
      "components": ["sf-image-selector"]
   }

   ```

Of course, you can still list in your **DesignerView.YourView.json** all the scripts you want to load. You can even combine both scripts and components, thus loading your custom scripts while in the same time working with _Feather_'s built-in components. 

The following list describes all components you can use:

| Component | Description  |
|---|---|
| **[sf-collection](https://github.com/Sitefinity/feather/wiki/Use-a-generic-collection-directive)** | Displays a collection of selectable items. |
| **[sf-tree](https://github.com/Sitefinity/feather/wiki/Use-a-generic-tree-directive)** | Displays a hierarchical collection of selectable items. |
| **[sf-infinite-scroll](https://github.com/Sitefinity/feather/wiki/Use-an-infinite-scroll-directive)** | Infinite scrolling through items. |
| **[sf-search-box](https://github.com/Sitefinity/feather/wiki/Use-a-search-box-directive)** | Interface for user input used by the searching functionality. |
| **[sf-sort-box](https://github.com/Sitefinity/feather/wiki/Use-a-sort-box-directive)** |  Functionality for displaying sort options. |
| **[sf-drag-drop](https://github.com/Sitefinity/feather/wiki/Use-a-drag-and-drop-directive)** | Add drag and drop functionality to an HTML element. |
| **[sf-flat-taxon-field](https://github.com/Sitefinity/feather/wiki/Use-a-flat-taxon-field)** | Select and create taxons by typing their name in a text box. |
| **[sf-image-field](https://github.com/Sitefinity/feather/wiki/Use-an-image-field-directive)** | Select and display an image from the existing libraries in your website. |
| **[sf-media-field](https://github.com/Sitefinity/feather/wiki/Use-a-media-field-directive)** | Select and display an document from the existing libraries in your website. |
| **[sf-news-selector](https://github.com/Sitefinity/feather/wiki/Use-a-news-selector)** | Select news from your Sitefinity application. |
| **[sf-page-selector](https://github.com/Sitefinity/feather/wiki/Use-a-page-selector)** | Select pages from your Sitefinity application. |
| **[sf-multisite-page-selector](https://github.com/Sitefinity/feather/wiki/Use-a-multisite-page-selector)** | Select pages, based on the sites and available languages in your Sitefinity application. |
| **[sf-taxon-selector](https://github.com/Sitefinity/feather/wiki/Use-a-flat-taxon-selector)** | Select taxa from a flat taxonomy like _Tags_ or a custom classification. |
| **[sf-hierarchical-taxon-selector](https://github.com/Sitefinity/feather/wiki/Use-a-hierarchical-taxon-selector)** | Select taxa from a hierarchical taxonomy like _Categories_ or a custom classification. |
| **[sf-dynamic-items-selector](https://github.com/Sitefinity/feather/wiki/Use-a-dynamic-items-selector)** | Select dynamic content items from your Sitefinity application. |
| **[sf-date-time-picker](https://github.com/Sitefinity/feather/wiki/Use-a-DateTime-picker)** | Simple way of selecting date and time. |
| **[sf-timespan-selector](https://github.com/Sitefinity/feather/wiki/Use-a-TimeSpan--selector)** | Select period by concrete dates or time interval. |
| **[sf-site-selector](https://github.com/Sitefinity/feather/wiki/Use-a-Site-selector)** | Select different sites defined in your Sitefinity application. |
| **[sf-language-selector](https://github.com/Sitefinity/feather/wiki/Use-a-Language-selector)** | Select different culture defined in your Sitefinity application. |
| **[sf-link-selector](https://github.com/Sitefinity/feather/wiki/Use-a-Link-selector)** | Generate hyperlinks to a website, a page from this site, an anchor in the text or an email. |
| **[sf-library-selector](https://github.com/Sitefinity/feather/wiki/Use-a-library-selector)** | Select from a list of all existing libraries in your website. |
| **[sf-image-selector](https://github.com/Sitefinity/feather/wiki/Use-an-image-selector)** | Display and retrieve one or several selected images. |
| **[sf-document-selector](https://github.com/Sitefinity/feather/wiki/Use-a-document-selector)** | Display and retrieve one or several selected documents. |
| **[sf-role-selector](https://github.com/Sitefinity/feather/wiki/Use-a-role-selector)** | Display and select from a list of all existing roles defined in your website. |