In this article we will demonstrate how to generate a detail template for the *MVC Dynamic content widget* that renders a *MVC Image gallery* widget inside itself. The gallery widget will display the related images of the dynamic item that is shown in the details view.

##Create a related images field##
1. Go to Sitefinity's administration panel -> *Administration*-> *Module builder* and create a dynamic type. For more information how to use the *Module builder*, see [Dynamic modules and the Module Builder](http://docs.sitefinity.com/overview-dynamic-modules-and-the-module-builder)  
2. In your dynamic type edit window, click the *Add a field...* button.  
3. In the *Add a field* dialog enter a name for your field, set it to be of type *Related media* and select *Images* in the field *What kind of media this field will manage?*.  
    For more information how to work with related data, see [Content relations: Related data](http://docs.sitefinity.com/content-relations-related-data)  
4. Click *Continue*
5. In the field *Display selected items on the frontend using...* sele