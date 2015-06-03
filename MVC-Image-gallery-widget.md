Use this widget to display a gallery of image thumbnails, where each image can be opened individually. You can choose image from the already uploaded.

**PREREQUISITES**: You uploaded at least one image. For more information, see [Upload images](http://docs.sitefinity.com/upload-images).

After you have dragged the _Image gallery_ widget on your page you can configure it to display images. 

To do this, click _Edit_ button in the upper-right corner of the widget. 
_Image gallery_ window appears, containing three tabs:

###Content tab

On Content tab you select which images to display in the gallery.

**NOTE:** If you are using multiple site management and the Libraries module uses data sources from more than one site, you must first choose the source from which you want to display images.
For more information, see [Multisite: Manage multiple sites](http://docs.sitefinity.com/multisite-manage-multiple-sites).

1. Select one of the following:

   * _From all libraries_  
   All images that are uploaded and published will be displayed in the gallery.

   * _From selected libraries only..._  
   A custom selection of libraries is displayed.
   To select one or more libraries from which you want to display images, click the *Select* button.

   * _From currently opened library_  
   All published images from the currently opened library will be displayed in the gallery.

2. Under _Narrow the selection_ you can further specify which images to display by choosing one of the following:

   * *All published images*  
   This is selected by default and displays all images selected in the previous step.

   * _Selection of images..._  
   You can narrow the displayed images, using categories, tags, and dates. Select one or more of the following:
    * _Categories..._  
   Select categories from which to display images.
    * _Tags..._  
   Select the tags by which to narrow down imagesthat are displayed.
    * _Date..._  
    Select one of the predefined time intervals or choose *Custom range…* to select a more specific time interval, in which the displayed images must be created.

  **NOTE**: You can select more than one filter and narrow down results using combinations of filters, for example by both categories and dates.

###List settings

List settings define how image are listed by the *Image gallery* widget. Choose one of the following options:

* *Use paging*  
Sitefinity divides the images into pages. In the input field, specify how many images per page to display.

* *Use limit*  
Sitefinity displays only a limited number of images . In the input field, specify how many images to display.

* *No limit and paging*  
Sitefinity displays all images that meet the requirements and filters you set in the *Content* tab.

* *Thumbnail size*  
Provides option for configuring size of image thumbnails. This size applies to the thumbnails of the images when widget is in List view mode.

* *Sort images*  
By default, last published images are listed on top. You can select a different sorting criterion:
	* *Last published*
	* *Last modified*
	* *By Title (A-Z)*
	* *By Title (Z-A)*
	* *As set in Advanced mode*  
	To sort the list of images by property that is not defined in the sort dropdown menu, you must add a new sorting expression in the designer’s *Advanced* mode. For example, to sort images using the *Extension* property of image, navigate to *Advanced -> Model* and, for *SortExpression*, add *Extension ASC*. As a result, in the sort dropdown menu, the *As set in Advanced mode* option is selected by default.

* _List template_  
Select the template you want to use to list images on the webpage.
Select one of the following:
 * _ThumbnailStrip_  
The Image gallery displays a horizontal strip of image thumbnails. When you click an image from the strip, a preview of the image is displayed above the thumbnail strip.
 * _ImageGallery_
The images are displayed as thumbnails. When clicked, the image is displayed together with image title, the user that has uploaded the image, the date of upload.
 * _OverlayGallery_  
The images are displayed as thumbnails. When clicked, the image is displayed as an overlay of the page together with its title.
 * _SimpleList_  
All images are displayed in a large size. The description of the images is displayed in tooltip text.

* _CSS classes_  
Expand *More options* section to specify CSS file names and apply additional CSS classes to the *Image gallery* widget when in list mode.

###Single item settings

Single item settings define how individual images are displayed. Choose one of the following options:

* *Open single item in...*  
Select one of the following options:
 * *Auto-generated page*  
When you click a image, it is displayed in an automatically generated page with the same layout as the list page.

 * *Selected existing page...*  
Select a page from the list of existing pages that has the desired layout. When you click on the image, it is displayed in this specific page. 

    **NOTE**: The page on which you want the image displayed, must have a _Image gallery_ widget added.

* *Image size*  
Provides option for configuring size of images. In the dropdown box, all predefined image sizes appear.

* *Detail template*  
Select the template you want to use to display image's details on the webpage.

* _CSS classes_  
Expand *More options* section to specify CSS file names and apply additional CSS classes to the *Image gallery* widget when the image details are opened.

###Advanced settings

In *Advanced* settings, you specify individual properties of the widget:

* *DetailsPageId*  
Gets the ID of the page you selected in the *Selected existing page...* option in the *Single item settings* tab page.

* *DetailTemplateName*  
Gets the template you selected in the *Detail template* dropdown menu in the *Single item settings* tab page.

* *ListTemplateName*  
Gets the template you chose in the *List template* dropdown menu in the *List settings* tab page.

* *OpenInSamePage*  
Defines whether when you click on a image thumbnail to open the detail view in a new window. The default value is *False*. 

###Model settings

Model settings display all properties directly bound to the *Image Gallery* widget model. Access these properties by clicking the *Model* button in *Advanced* settings.

* *DetailCssClass*  
Gets and sets an additional CSS class to the detail view of an image.

* *DisplayMode*  
Gets the value you selected in the *Simple List settings* tab page:
	* *Paging*  
    This is the default option.
	* *Limit*
	* *All*

* *EnableSocialSharing*  
To enable users to share your content in Facebook, Google+, Twitter, and so on, set the value of this property to **True**. By default, the value is **False**.  
  **NOTE**: The way your content is shared also depends on the settings that you applied in [Basic settings](http://www.sitefinity.com/documentation/documentationarticles/user-guide/basic-settings/social-sharing).

* *FilterExpression*  
Filters image based on an additional filter expression.

* *ItemsPerPage*  
Defines the number of image per page when paging is enabled. The default value is **20**.

* *ListCssClass*  
Gets and sets an additional CSS class to the list view.

* *ParentFilterMode*  
Gets the option that you chose for libraries in the *Content* tab page. The possible values you can chose from are:

 * *All*  
    This is the default option.
 * *Selected*
 * *CurrentlyOpen*

* *ProviderName*  
If you have more than one providers added, you can use a image provider different than the default one. To do this, specify the name of this provider.  
  **NOTE**: If you leave this property value empty, the default image provider is used.

* *SelectionMode*  
Gets the option that you chose for images under *Narrow selection by...* in the *Content* tab page. The possible values you can chose from are:

	* *AllItems*  
    This is the default option.
	* *FilteredItems*

* *SerializedAdditionalFilters*  
In case images are filtered based on a date, tags, or categories, the IDs of the selected filter criterions are serialized and populated in that field. 

* *SerializedSelectedItemsIds*  
In case image are specifically selected, the IDs of the selected images are serialized and populated in that field. For example:
**["3f47d0b8-2d22-6e58-888c-ff0000bfc4e0"]**

* *SerializedSelectedParentsIds*  
In case image libraries are specifically selected, the IDs of the selected libraries are serialized and populated in that field. For example:
**["3f47d0b8-2d22-6e58-888c-ff0000bfc4e0"]**

* *SerializedThumbnailSizeModel*  
Contains serialized settigns for size of the thumbnails. Specified size is used in the frontend of the *Image Gallery* widget when displayed in list mode.

* *SerializedImageSizeModel*  
Contains serialized settigns for size of the images. Specified size is used in the frontend of the *Image Gallery* widget when displayed in details mode.

* *SortExpression*  
Adds additional sorting expression for the images. The default value is **PublicationDate DESC**. 