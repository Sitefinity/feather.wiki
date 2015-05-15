Use the *Breadcrumb* widget to display the path to the current page. This helps your users to navigate the website. 

![Image title](Documentation/Images/Breadcrumb.png)

To configure the *Breadcrumb* widget, perform the following:

1. Click *Edit* button in the upper-right corner of the widget. The *Edit* window appears where you can configure the following:

2. In *What to include in the breadcrumb*, choose one of the following radio buttons:
   - 'Full path to the current page'. The system displays the full path to the current page, starting from the homepage.
   - 'Path starting from a specific page..'. The system displays the path from a selected page to the current page.
          * Click Select a page button.
          * Select a page from the selector and click Done selecting. You must select a page that is a parent of the current page.

3. Select whether you want to:
   * Show *Home page link* - This displays the home page at the beginning of the breadcrumb.
   * Show *Current page in the end of the breadcrumb* - This displays the current page as a link at the end of the breadcrumb.
   * Show *Group pages in the breadcrumb* - A group page is a container for pages and does not have its own content. It redirects to its first child page.

###Advanced settings
 In Advanced settings, you specify individual properties of the widget:
   * TemplateName - Gets the template you chose in the Breadcrumb template dropdown menu.

###Model settings
* AllowVirtualNodes - If you have an ecommerce site and you want the currently open product to be displayed in the breadcrumb, enter true.
* BreadcrumbIncludeOption. You can specify one of the following value:
      - CurrentPageFullPath - The system displays the full path to the current page, starting from the homepage.
      - SpecificPagePath - In case you want the breadcrumb to start from a specific path. A valid guid(Id) should be provided in the _StartingPageId_ field.
* CssClass - Gets and sets an additional CSS class to the view.
* ShowCurrentPageInTheEnd - Displays the current page as a link at the end of the breadcrumb if this field is set to true.
* ShowGroupPages - Displays group pages as a link in the breadcrumb if this field is set to true.
* ShowHomePageLink - This displays the home page at the beginning of the breadcrumb if this field is set to true.
* SiteMapProviderName - The name of the site map provider that will be use for loading the site map.
* StartingPageId - A valid guid(Id) that represents the page which will be displayed in the start of the breadcrumb. 