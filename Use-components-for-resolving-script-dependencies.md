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
| **[sf-collection](Use-a-generic-collection-directive)** | Displays a collection of selectable items. |
| **[sf-tree](Use-a-generic-tree-directive)** | Displays a hierarchical collection of selectable items. |
| **[sf-infinite-scroll](Use-an-infinite-scroll-directive)** | Infinite scrolling through items. |
| **[sf-search-box](Use-a-search-box-directive)** | Interface for user input used by the searching functionality. |
| **[sf-sort-box](Use-a-sort-box-directive)** |  Functionality for displaying sort options. |
| **[sf-drag-drop](Use-a-drag-and-drop-directive)** | Add drag and drop functionality to an HTML element. |
| **[sf-flat-taxon-field](Use-a-flat-taxon-field)** | Select and create taxons by typing their name in a text box. |
| **[sf-image-field](Use-an-image-field-directive)** | Select and display an image from the existing libraries in your website. |
| **[sf-media-field](Use-a-media-field-directive)** | Select and display a document or a video from the existing libraries in your website. |
| **[sf-news-selector](Use-a-news-selector)** | Select news from your Sitefinity application. |
| **[sf-page-selector](Use-a-page-selector)** | Select pages from your Sitefinity application. |
| **[sf-multisite-page-selector](Use-a-multisite-page-selector)** | Select pages, based on the sites and available languages in your Sitefinity application. |
| **[sf-taxon-selector](Use-a-flat-taxon-selector)** | Select taxa from a flat taxonomy like _Tags_ or a custom classification. |
| **[sf-hierarchical-taxon-selector](Use-a-hierarchical-taxon-selector)** | Select taxa from a hierarchical taxonomy like _Categories_ or a custom classification. |
| **[sf-dynamic-items-selector](Use-a-dynamic-items-selector)** | Select dynamic content items from your Sitefinity application. |
| **[sf-date-time-picker](Use-a-DateTime-picker)** | Simple way of selecting date and time. |
| **[sf-timespan-selector](Use-a-TimeSpan--selector)** | Select period by concrete dates or time interval. |
| **[sf-site-selector](Use-a-Site-selector)** | Select different sites defined in your Sitefinity application. |
| **[sf-language-selector](Use-a-Language-selector)** | Select different culture defined in your Sitefinity application. |
| **[sf-link-selector](Use-a-Link-selector)** | Generate hyperlinks to a website, a page from this site, an anchor in the text or an email. |
| **[sf-library-selector](Use-a-library-selector)** | Select from a list of all existing libraries in your website. |
| **[sf-image-selector](Use-an-image-selector)** | Display and retrieve one or several selected images. |
| **[sf-document-selector](Use-a-document-selector)** | Display and retrieve one or several selected documents. |
| **[sf-role-selector](Use-a-role-selector)** | Display and select from a list of all existing roles defined in your website. |
| **[sf-user-selector](Use-a-user-selector)** | Display and select from a list of all existing users defined in your website. |
| **[sf-feed-selector](Use-a-feed-selector)** | Display and select from a list of the existing feeds defined in your website. |
| **[sf-mailing-list-selector](Use-a-mailing-list-selector)** | Display and select from a list of the existing mailing lists defined in your website. |