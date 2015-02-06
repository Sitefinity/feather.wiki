The Feather's directive *sfFlatTaxonomyField* provides you with the ability to select and create tags by typing the desired name in a text box.

## Adding the field
To add the field to your page, please follow these steps:

1. Add the path to the file in your designer view json file, in the *scripts* array:
    ``` json
"client-components/fields/flat-taxonomy-field/sf-flat-taxonomy-field.js"
    ```

2. Drop the directive's tag in your designer
    ``` html
<sf-flat-taxonomy-field sf-model='selectedTags'></sf-flat-taxonomy-field>
    ```

### Directive's API
**Attribute** *sf-model*  
**Type** *Array*  
**Binding** *Two way*  
You can bind an array property to this attribute in order to get or set the selected tags.  
Each object in the array contains *Id* and *Title* of the tag.

**Attribute** *sf-autocomplete*  
**Type** *Boolean*  
**Binding** *One way*  
If set to *true*, when you type in the text box a dropdown with suggested tags will appear.

## Field's behavior
* If you type a tag's name, it will be added next to the other selected tags.
* You can remove selected tags by clicking on their *X* button or with the keyboard's *backspace*.
* If you type a name of a tag that doesn't exist, it will be created in Sitefinity