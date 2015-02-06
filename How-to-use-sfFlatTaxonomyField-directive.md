The Feather's diective sfFlatTaxonomyField provides you with the ability to select and create tags by typing the desired name in a text box.

## Adding the field
To add the field to your page, please follow these steps:

1. Add the path to the file in your designer view json file, in the *scripts* array:
    ``` json
"client-components/fields/flat-taxonomy-field/sf-flat-taxonomy-field.js"
    ```

2. Drop the directive's tag in your designer
    ``` html
<sf-flat-taxonomy-field sf-model='selectedTags' sf-autocomplete='true'></sf-flat-taxonomy-field>
    ```