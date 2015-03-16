_Feather_'s components are a powerful way of describing script dependencies. Every component in _Feather_ requires a list of scripts to run. For example if you want to use the *sf-image-selector* in your designer-view, you have to describe the 26 scripts it depends on (see [Use-an-image-selector](Use-an-image-selector)). With components, you only need to add **one** dependency - in this case "sf-image-selector", making your DesignerView.YourView.json look like this:

```JSON
   {
      "priority": 1,
      "components": ["sf-image-selector"]
   }

   ```

This won't change the other way of describing dependencies - you can still list all the scripts you want to load in your DesignerView.YourView.json. You can even combine both scripts and components, allowing you to load your custom scripts while still using _Feather_'s built-in components. 

Here is a list of all components you can use:

| Component | Description  |
|---|---|
| **sf-collection** | Display a collection of selectable items. |
| **sf-tree** | Display a hierarchical collection of selectable items. |
| **sf-infinite-scroll** | Infinite scrolling through items. |
| **sf-search-box** | Interface for user input used by the searching functionality. |
| **sf-sort-box** |  Functionality for displaying sort options. |
| **sf-drag-drop** | Add Drag & Drop functionality to an HTML element. |
| **sf-flat-taxon-field** | Select and create taxons by typing their name in a text box. |
| **sf-image-field** | Select and display an image from the existing libraries in your website. |
| **sf-news-selector** | Select news from your Sitefinity application. |
| **sf-page-selector** | Select pages from your Sitefinity application. |
| **sf-multisite-page-selector** | Select pages, based on the sites and available languages in your Sitefinity application. |
| **sf-taxon-selector** | Select taxa from a flat taxonomy like Tags or a custom classification. |
| **sf-hierarchical-taxon-selector** | Select taxa from a hierarchical taxonomy like Categories or a custom classification. |
| **sf-dynamic-items-selector** | Select dynamic content items from your Sitefinity application. |
| **sf-date-time-picker** | Simple way of selecting date and time. |
| **sf-timespan-selector** | Select period by concrete dates or time interval. |
| **sf-site-selector** | Select different sites defined in your Sitefinity application. |
| **sf-language-selector** | Select different culture defined in your Sitefinity application. |
| **sf-link-selector** | Generate hyperlinks to a website, a page from this site, an anchor in the text or an e-mail. |
| **sf-library-selector** | Select from a list of all existing libraries in your website. |
| **sf-image-selector** | Display and retrieve one or several selected images. |
| **sf-role-selector** | Display and select from a list of all existing roles defined in your website. |

