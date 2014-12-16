The following articles demonstrates how to access properties of the Model in the Dynamic Content MVC views.

Each Dynamic Model is bound to DynamicContentItem that holds the properties of the dynamic content items. You can get/set the related data, fields, or even call helper methods that Feather offers to populate the views.

###Access related data field

If your dynamic content type has a related data field, you can access it through 

Model.Item.Fields.*RelatedDataFieldName*

For example in the Feather SandBox, you can see how the *Country* detail view is accessing the **MainPicture** related data field:

See the full code sample below:

 ```
@*Start MainPicture field*@
@if(Model.Item.Fields.MainPicture != null)
{
    <img src='@Model.Item.Fields.MainPicture.Fields.MediaUrl' alt='@Model.Item.Fields.MainPicture.Fields.AlternativeText' title='@Model.Item.Fields.MainPicture.Fields.Title' />
}
@*End MainPicture field*@
 ```

###Access direct properties of the DynamicContentItem

You can get the basic properties of the dynamic content item as PublicationDate, Location, Description etc as shown below:

Model.Item.Fields.*PropertyName*

where PropertyName is the name of the property that you want to access.
