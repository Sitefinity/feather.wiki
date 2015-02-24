Use this widget to display a single image on your page. You can choose an image from the already uploaded images or upload a new image.

## Configure the Image widget

1. To do this, click _Edit_ button in the upper-right corner of the widget.The _Image_ window appears.
2. Choose between the following:
  * **_Select image_**  
    The system displays Recent Images. You can filter by My Images or All Libraries.

    _Other filter options_ dropdown in the right side of the window enabled you to filter by Library, Categories, Tags or Dates. Filter by Library is default option.  

    In the bottom part of the window, select _Sorting and view_. Dropdown with sorting options and grid and list view of images are enabled.  

    You can search for an image by its name. If you are searching for an image that has language versions, you can enable the option to get search results that include the image, even though it may be in a language different than the one currently selected.  
For more information, see [Administration: Enable multilingual search results in media libraries.](http://docs.sitefinity.com/administration-enable-multilingual-search-results-in-media-libraries)  
    Search results depend on _Enable search results only in selected folder and its subfolders_ setting in _Administration > Settings > Advanced setting > Libraries_. 

        1. In the right side of the window, select the library where the image you want to display is located. The system displays all images and libraries in this library.
        2. Click the image you want to display.
        3. Click _Done_. 

  * **_Upload image_**
        1. In the right side of the window, select Upload image.
        2. To upload an image, drag and drop it in the window or click _Select image from your computer_, browse your computer to find the image you want to upload and click Open. You can select and display only one image.
        3. Select the library where you want to put the image, by clicking _Change_ button of _Where to store the uploaded image?_. The tree with all created libraries appears. Select the library and click _Done selecting_.
        4. You can change the _Title_ of the image.
        5. In _Alternative text_ input field, enter text that is used for accessibility reasons and by search engines.
        6. Change the categories and the tags which the image is assigned to, by expanding Categories and tags. Select categories and add tags to the image. For more information, see [Add categories and tags to content items.](http://docs.sitefinity.com/add-categories-and-tags-to-content-items)
        7. Click _Upload_.

If you are using multiple site management and the _Libraries_ module uses data sources from more than one site, you must first choose the source from which you want to display images or where an image, uploaded from your computer, will be saved. To do this, use the dropdown button in the upper-right corner of the window and select a provider.  
For more information, see [Multisite: Manage multiple sites.](http://docs.sitefinity.com/multisite-manage-multiple-sites)  

**Set up image properties**  
After you select an image or upload new one, Image Properties window appear. Type, file size and upload date are displayed for the image.
  1. To change the selected image, click _Change_ image button and select or upload new image.
  2. To edit the image, click _Edit all properties_.
The _Edit image_ window opens. Perform procedure [Edit images.](http://docs.sitefinity.com/edit-images)
  3. Title.  
Less than 35 characters are recommended for Title. A counter for characters is available next to the Title textbox.
  4. Alternative text.  
Less than 35 characters are recommended for Alternative text. A counter for characters is available next to the Alternative text textbox.
  5. If you want the user to be able to view the image in its original size by clicking it, select the _This image is a link…_ checkbox and then select _To the image in its original size_. Or you can make your image a link to a selected page. Then select _To selected page…_ option and select a page from your site.
  6. Youn can display the image in size different than its original size. In _Image size_ dropdown select the width to which you want to resize the image.  
In the dropdown box, all predefined image sizes appear. 

  If you select _Custom size…_ you can create a custom thumbnail. Select _Resize to area_ or _Crop the area_ from _Resize image_ dropdown in Custom thumbnail size window. _What’s this?_ tooltip displays the difference between the original and resized image. Set _Max width_ and _Max height_ for _Resize to area_ option or _Width_ and _Height_ for _Crop to area_ option. You may check _Resize smaller images to bigger dimensions_ and select High, Medium or Low from _Quality_ dropdown.  
Once a custom thumbnail is created, you can edit custom size by selecting _Edit custom size..._  from _Image size_ dropdown.
  7. Select Image widget template from _Template_ dropdown. You 
  8. To apply CSS classes to Image widget you need to expand _More option_ and type your css classes in _CSS classes_ field.
  9. In case you created predefined styles, you can use the Style dropdown menu, which lists your predefined styles. For more information about predefined styles, see [Adding predefined styles to widget](https://github.com/Sitefinity/feather/wiki/Adding-predefined-styles-to-widget). 
  10. When you are finished, click _Save_.
The _Image_ window closes and the _Image_ widget is configured to display the image you have selected. 

If your site is multilingual and the page you are editing is synchronized with another translation, when you edit the widget, the _Save to all translations_ button appears. If you click it, the current widget configuration will be saved to all translations, else, if you click _Save_, the widget configuration is saves only to the current translation, but the pages are still synchronized. If your pages are synchronized, you can have different widget configurations, but you cannot have different widgets.

## Create new widget templates

### From the backend

To create a new Image widget template for the Image widget in the backend: 
  1. Navigate to Design -> Widget Templates -> Create a template. 
  2. From the dropdown menu, choose Image (MVC).  
**Note:** The name of your template must start with *Image*.  

Once you create the new Image template, you can use it when you open the Image widget for editing.

### In the file system

You can also create a new Image widget template by adding it directly into the file system: 
  1. Navigate to the project folder -> ~\MVC\Views. 
  2. Create an Image folder. 
  3. Add a new view as a .cshtml file with "_Image_" in its name. 

Once you create the new Image template, you can use it when you open the Image widget for editing.