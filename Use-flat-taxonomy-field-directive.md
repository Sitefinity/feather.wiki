### Note that the library selector is still beta. In other words this component is under development and is subject to change.

The Feather's directive *sfFlatTaxonField* provides you with the ability to select and create taxons by typing the desired name in a text box.

## Adding the field
To add the field to your page, please follow these steps:

1. Add the path to the file in your designer view json file, in the *scripts* array:
    ``` json
  "Mvc/Scripts/ng-tags-input.min/ng-tags-input.min.js",
  "client-components/selectors/common/sf-services.js",
  "client-components/selectors/taxonomies/sf-flat-taxon-service.js",
  "client-components/fields/sf-fields.js",
  "client-components/fields/flat-taxon-field/sf-flat-taxon-field.js"
    ```

2. Drop the directive's tag in your designer
    ``` html
<sf-flat-taxon-field sf-model="model.tags" sf-taxonomy-id="CB0F3A19-A211-48a7-88EC-77495C0F5374"></sf-flat-taxon-field>
    ```

### Directive's API
**Attribute** *sf-model*  
**Type** *Array*  
**Binding** *Two way*  
You can bind an array property to this attribute in order to get or set the selected taxons.  
Each element in the array contains *Id* of the taxon.

**Attribute** *sf-taxonomy-id*  
**Type** *Guid*  
**Binding** *One way*  
Contains the id of the taxonomy.

**Attribute** *sf-provider*  
**Type** *String*  
**Binding** *One way*  
Contains the taxonomy provider.

**Attribute** *sf-enable-auto-complete*  
**Type** *Boolean*  
**Binding** *One way*  
If set to *true*, when you type in the text box a dropdown with suggested taxons will appear.

## Field's behavior
* If you type a taxon's name, it will be added next to the other selected taxons.
* You can remove selected taxons by clicking on their *X* button or with the keyboard's *backspace*.
* If you type a name of a taxon that doesn't exist, it will be created in Sitefinity