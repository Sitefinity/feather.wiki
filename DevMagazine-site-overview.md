The *DevMagazine* demo site is the pilot Sitefinity demo project, written in pure MVC and demonstrating Feather functionality and capabilities. The demo site is primarily aimed at frontend developers, as it showcases how they can easily and quickly create any Sitefinity site using intuitive methods for developing UI components. For more information about Feather project, see the [Feather wiki] (https://github.com/Sitefinity/feather/wiki).

Click *[here](http://devmagazine.cloudapp.net/)* to browse the DevMagizne web site.

### Overview

The *DevMagazine* site is an online magazine where you can read technical articles on IT topics. You can view the demo site on a variety of devices (desktop computers, tablets, and smartphones), as it is designed with using responsive web design methods. Each article on the site is associated to a certain issue that the article attempts to resolve. You have a number of options to filter the articles:

  * By topics - *.NET*, *Mobile*, *Testing*, *Web*, and so on.
 To filter articles by topics, just select any of the menu items (topics) in the navigation bar. 

  * By issues to which the articles are associated. 
 To filter the articls by issue, from the navigation bar select *Issues* and select an issue. 

  * By authors - you can find all articles written by a specific author. 
  For each article, you can see information about its author - short biography, job title, avatar, and so on. To search by author, on the home page scroll and find the *Authors* section. When you click on the author's image or name, you are redirected to the author's details, which includes all articles written by the author. 


### Technical overview

The *DevMagazine* demo site is based on the popular frontend framework [Bootstrap](http://getbootstrap.com/). By using the *Bootstrap* framework, you can build a responsive, mobile-first design and projecy by taking advantage of [Feather's resource packages](https://github.com/Sitefinity/feather/wiki/Feather-resource-packages). Feather uses the *Bootstrap* framework because of its popularity, but you can built packages with any other frontend framework, for example, *SemanticUI* or *Foundation*. 

#### Structure

The *DevMagazine* project consists of three parts - the *SitefinityWebApp* and four code libraries - **DevMagazine.Core**, **DevMagazine.Issues**, **DevMagazine.Authors** and **DevMagazine.Search**. 

*DevMagazine.Core* - this code library contains generic methods that work with the Sitefinity API.

*DevMagazine.Issues* - this code library contains the UI components related to the Issues module.

*DevMagazine.Authors* - this code library contains the UI components related to the Authors module.

*DevMagazine.Search* - this code library contains the UI components related to the Search functionality.

*SitefinityWebApp* - as any other Sitefinity application, the *SitefinityWebApp* contains all the information required for a Sitefinity site plus the Feather ResourcePackages (Bootstrap), and all widget templates.

#### Pages and templates

Similar to any Sitefinity site, the *DevMagazine* demo site is organized by pages and a page template. The page template is based on the *Bootstrap* framework, backed by Feather's resource packages. For details, see [Page templates based on layout files with Feather](https://github.com/Sitefinity/feather/wiki/Page-templates-based-on-layout-files-with-Feather). Several Sitefinity pages are created just to serve dor preview specific content - *Issues*, *Authors*, *Topics*, and so on.

#### Navigation

The *DevMagazine* demo site has fixed navigation to make filtering of the articles by topics easier and the search capabilities faster. As this navigation is part of every page, you drag the Feather *Navigation* widget on the page template itself. Each topic represents a tag and each article is classified by a tag field. The filtering is achieved by the taxonomy selector provided by Sitefinity Feather. In the selector, you can filter by tags each particular Feather widget, for exmaple *News*. 

#### Articles

Articles represent *News* items in Sitefinity with a related author and image. Feather provides several ready-to-use content widgets: *News*, *Content Blocks*, and *Navigation*. As articles are representing Sitefinity *News* items, they are displayed on the site by the Feather *News* widget. Since there are specific appearance requirements, you replace the template of the widget with a custom one. For details how to do this, see [Change MVC widget templates](https://github.com/Sitefinity/feather/wiki/Change-MVC-widget-templates). 
Similar to any other Sitefinity widget, the *News* widget in Feather is built to support the **Master/Detail** functionality. Therefore, two views are used - *Index* and *Details*. For more details, see [How to implement a Master Detail content controller](https://github.com/Sitefinity/feather/wiki/How-to-implement-a-Master-Detail-content-controller).  
Filtering of articles by topic is achieved by using a taxa selector in the designer of the *News* widget. For details how to do this, see [Use a taxon selector](https://github.com/Sitefinity/feather/wiki/Use-a-taxon-selector). 

#### Authors

Authors are represented by the dynamic content type *Authors*. The author's details and information are populated in the corresponding field and the avatar of the author is created by using a related media field - an image. For more details, see [Content relations](http://www.sitefinity.com/documentation/documentationarticles/related-data-field). 
To display a list of all the authors on the site, you create a new custom Feather widget. For details how to do this, see [Create custom feather widget](https://github.com/Sitefinity/feather/wiki/Create-a-%E2%80%9CHello-World%E2%80%9D-MVC-widget-in-a-separate-assembly)

#### Issues

Issues in the *DevMagazine* demo site are also represented by a dynamic content type *Issues*. Each issue has a *Title*, *IssueNumber*, and *Description*. These fields are standart *Short text* fields. However, to display the relations between issues and other items, you create several related data items: 

  * *FeaturedArticle* - related data item pointing to the featured article
  * *IssueCover* - each issue has a cover photo which is saved in the Sitefinity *Images* library. This field relates the issue and the image.
  * *IssueDocument* - each issue is a document that users can download. As documents are stored in the Sitefinity *Documents* library, this field relates the issue and the document.
  * *Articles* - each issue has a relationship to one or many articles and the field represents this relationship.

#### Topics

Topics are displayed in the navigation bar as items that you can select - *.NET*, *Web*, *Testing*, *Cloud*, *Desktop*, *Mobile*. Each topic leads to a list of related articles. Topics represent Sitefinity pages with *News* widgets on each of them. You can filter each *News* widget by tags using the tag selector in the designer.

#### Search 

The *DevMagazine* provides search capability, as well, via the *Search* button in the *Navigation* bar. You use a custom search widget to serve the search functionality. Once you hit the *Enter* key, the window location is redirected to the *Results* page. The search implementation in the demo site uses the Sitefinity Search engine, which enhances its capabilities and speed.

#### Social sharing

As any website nowadays, the *DevMagazine* demo site provides a social share widget. This actually is a *Content* widget placed in the page template. The widget contains icons and the corresponding URLs.

#### Custom widgets

The *DevMagazine* demo site uses two custom MVC widgets - *Authors* and *Issues*. There are several key functionalities that are added to the widgets to improve the overall performance of the site:

- endless paging with standalone response - the *Issues* widget is implemeted using this feature. Each time issues are requested, only a predefined value of the issues is loaded with the option to load more. To load more issues, you use AJAX call. Only one response is generated and this reponse contains all the required issues info.

- cache invalidation - *Issues* and *Authors* are cached on their first load in the *Master* view. The information for a specific issue or author is cached in the *Detail* view when requesting the item by URL. This improves the overall performance of the site drastically.

- Integration with the *Content Location* service - for more details, see [Canonical URLs](http://www.sitefinity.com/documentation/documentationarticles/enabling-and-disabling-canonical-urls-service) for more info

- **Master/Detail** functionality - widgets support this functionality by using the **Details** and **Index** controller actions. For more details, see [How to implement a Master Detail content controller](https://github.com/Sitefinity/feather/wiki/How-to-implement-a-Master-Detail-content-controller).  

### Requirements

* Sitefinity license

* .NET Framework 4

* Visual Studio 2012

* Microsoft SQL Server 2008R2 or later versions

### Prerequisites

Clear the NuGet cache files. To do this:

1. In Windows Explorer, open the **%localappdata%\NuGet\Cache** folder.
2. Select all files and delete them.

You need to attach the database files to your SQL Server. To do this:

1. In SQL Management Studio, open the context menu of _Databases_ and click _Restore Database..._
1. Select _Device_ and click the browse button marked with three dots: [...] .
1. Click the _Add_ button and navigate to _SitefinityWebApp_ -> *App_Data* folder.
1. Select the **DevMagazine.bak** file and click _OK_.
1. Click _OK_.

### Installation instructions:


1. In Solution Explorer, navigate to _SitefinityWebApp_ -> *App_Data* -> _Sitefinity_ -> _Configuration_ and select the **DataConfig.config** file. 
2. Modify the **connectionString** value to match your server address.
3. Build the solution.
 
### Login

To login to Sitefinity backend, use the following credentials: 

**Username:** admin

**Password:** password
