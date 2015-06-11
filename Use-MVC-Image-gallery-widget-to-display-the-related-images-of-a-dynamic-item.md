In this article we will demonstrate how to generate a detail template for the *MVC Dynamic content widget* that renders a *MVC Image gallery* widget inside itself. The gallery widget will display the related images of the dynamic item that is shown in the details view.

##Create a related images field##
1. Go to Sitefinity's administration panel -> *Administration*-> *Module builder* and create a dynamic type. For more information how to use the *Module builder*, see [Dynamic modules and the Module Builder](http://docs.sitefinity.com/overview-dynamic-modules-and-the-module-builder)  
2. In your dynamic type edit window, click the *Add a field...* button.  
3. In the *Add a field* dialog enter a name for your field, set it to be of type *Related media* and select *Images* in the field *What kind of media this field will manage?*.  
    For more information how to work with related data, see [Content relations: Related data](http://docs.sitefinity.com/content-relations-related-data)  
4. Click *Continue*
5. In the field *Display selected items on the frontend using...* select *Custom* from the dropdown.  
6. In the *Type or Virtual path of the custom widget* textbox enter the full type name of the *Image gallery controller*:  
    ```
Telerik.Sitefinity.Frontend.Media.Mvc.Controllers.ImageGalleryController
    ```
7. Click *Done*.
8. Click *Finish* and in the displayed dialog check the option *Update widget templates as well*.  

Now when you open the details of an item with related images in the *Dynamic content* widget, you will see its images rendered by an *Image gallery* widget in *Overlay* mode.

##Modify the settings of the Image gallery##
The *Image gallery* widget is called from the details view of the *Dynamic content* widget and this is the place where its settings could be modified.  
To edit the details view, go to Sitefinity's administration panel -> *Design* -> *Widget templates* and open the *Detail.[Name of your type]*.  
Here is an example how the *Image gallery* widget is rendered:
```
@*Start MyRelatedImages field*@
@Html.Action("RelatedData",
    "ImageGallery",
    new {relatedItem = Model.Item.DataItem,
        relatedDataViewModel = new RelatedDataViewModel()
        {
            RelatedItemType = "Telerik.Sitefinity.DynamicTypes.Model.MyModule.MyType",
            RelatedFieldName= "MyRelatedImages",
            RelationTypeToDisplay = "Child"
        }})
@*End MyRelatedImages field*@
```  
We are using the ASP.NET MVC's helper method *Html.Action* to render the *RelatedData* action of the *ImageGalleryController*. To modify the model of the *Image gallery* we have to pass the desired settings as a params to the *Html.Action* method.