Use this widget to display a single document on your page. You can choose a document from the already uploaded documents or upload a new document.
The *Document link* widget uses the **sfMediaField** directive and **sfDocumentSelector**. For more details, see [Use a media field directive](Use-a-media-field-directive) and [Use a document selector](Use-a-document-selector).

## Configure the Document link widget

After you place the *Document link* widget on your page, you must configure it to display a document: 

1. Click _Edit_ button in the upper-right corner of the widget. The _Document_ window appears.
2. Choose between the following options:
  * **_Select document_**  
    The system displays the documents uploaded most recently. You can filter by *My Documents* or *All Libraries*.

    1. To filter by library, categories, tags, or dates, expand the *Other filters option* dropdown.  
    2. To choose sorting options and change the layout of the view, click on _Sorting and view_.  
    3. To search for a document, start typing its name.  
    Search results depend on _Enable search results only in selected folder and its subfolders_ setting in _Administration > Settings > Advanced setting > Libraries_.  
    **NOTE:** If you are searching for a document that has language versions, you can enable the option to get search results that include the document, even though it may be in a language different than the one currently selected.  
    For more information, see [Administration: Enable multilingual search results in media libraries.](http://docs.sitefinity.com/administration-enable-multilingual-search-results-in-media-libraries).  

    4. To display a specific document, select the library where the document you want to display is located.  
    5. Click the document you want to display.  
    6. Click the _Done_ button.  

  * **_Upload document_**
    1. In the right side of the window, select *Upload document*.
    2. To upload a document, do one of the following:
        
        * Drag and drop the document in the window
        * Click _Select document from your computer_, browse your computer to find the document you want to upload. Click *Open*.  
    **NOTE:** You can select and display only one document.
    3. To change the default library where documents are uploaded, click the *Change* button. Select the library and click _Done selecting_.
    4. Optionally, change the _Title_ of the document.
    5. To change the categories and the tags of the document, expand the *Categories and tags* section. For more information, see [Add categories and tags to content items.](http://docs.sitefinity.com/add-categories-and-tags-to-content-items)
    7. Click _Upload_.

If you are using multiple site management and the _Libraries_ module uses data sources from more than one site, you must first choose the source from which you want to display documents or where a document, uploaded from your computer, is saved. To do this, use the dropdown menu in the upper-right corner of the window and select a provider.  
For more information, see [Multisite: Manage multiple sites.](http://docs.sitefinity.com/multisite-manage-multiple-sites)  

**Set up document properties**  
After you select a document or upload a new one, you can see the document properties such as type, file size, and upload date. 

To change the selected document, click _Change_ document button and select or upload new document.

To edit document properties:

1. To edit general document properties, click _Edit all properties_.
You can edit categories, tags, URL, and so forth. For more information, see [Edit the properties of documents and files.](http://docs.sitefinity.com/edit-the-properties-of-documents-and-files)
2. You can edit the following properties:  
    * _Title_ 
    * _Alternative text_ 
3. To enable users to view the image in its original size by clicking on it, select the _This image is a link…_ checkbox and then select _To the image in its original size_. 
4. To make your image link to a selected page, click the _To selected page…_ option and specify a page from your site.

5. To display the image in size different than its original size, in _Image size_ dropdown menu, do one of the following:
	* Select one of the predefined image sizes
	For more information, see [Thumbnails](http://docs.sitefinity.com/thumbnails).
	* To create a custom thumbnail, select *Custom size* and specify image width and height 
For more information, see [Thumbnails](http://docs.sitefinity.com/thumbnails) » Step 4 to Step 10.

6. From the _Template_ dropdown menu, select a widget template to use for this *Image* widget. 
7. To apply additional CSS classes to the widget, expand *More options* section and specify CSS file names.
8. In case you created predefined styles, you can use the *Style* dropdown menu, which lists your predefined styles. For more information, see [Adding predefined styles to widget](https://github.com/Sitefinity/feather/wiki/Adding-predefined-styles-to-widget). 
  
9. Click _Save_.

**Configure the Image widget in multilingual enviroment**

If your site is multilingual and the page you are editing is synchronized with another translation, when editing the widget, you can see a _Save to all translations_ button. Once you click the button, the current widget configuration is saved to all translations. Otherwise, the widget configuration is saved just for the current translation. Pages are still synchronized. Thus, you can synchronize pages and have different widget configurations, but you cannot have different widgets.

## Create new widget templates

You can create new widget templates for the *Image* widget either in Sitefinity backend, or in the file system. 

Create templates in the backend:

  1. Navigate to *Design* -> *Widget Templates* -> *Create a template*. 
  2. From the dropdown menu, choose *Image (MVC)*.  
**NOTE:** The name of your template must start with *Image*.  

Once you create the new *Image* widget template, you can use it when you open the widget for editing.

Create templates in the file system:

  1. Open the project folder and navigate to **~\MVC\Views**. 
  2. Create a folder, named **Image**. 
  3. Add a new view, as a **.cshtml** file. The view must contain *Image* in its file name.

Once you create the new *Image* widget template, you can use it when you open the widget for editing.