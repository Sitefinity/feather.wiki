*Feather's* **sfFlatTaxonField** directive enables you to select and create taxons by typing their name in a text box. When you type a taxon's name, it is added next to other selected taxons. You can remove any selected taxons by clicking on their *X* button or by pressing *backspace* on your keyboard. If you type a name of a taxon that doesn't exist, it is automatically created in *Sitefinity*.
 
#### Attributes
| Attribute  | Type | Binding| Description  |
|---|---|---|---|
| **sf-model**  | *Array*  | *Two way*  | You can bind an array property to this attribute in order to get or set the selected taxons. Each element in the array contains *Id* of the taxon. |
| **sf-taxonomy-id** |  *Guid*  | *One way*  | Contains the id of the taxonomy. |
| **sf-provider**  | *String*  | *One way*  | Contains the taxonomy provider. |
| **sf-enable-auto-complete**  | *Boolean*  | *One way*  | If set to *true*, when you type in the text box a dropdown with suggested taxons will appear. |

## Add the flat taxon field directive

The following example demonstrates how to add a generic tree directive in a widget designer's view.

1. In the **DesignerView.YourView.json** file, add the path to the following files located in the **scripts** array:

    ``` json
  {
  "priority": 1,
  "scripts": [
        "Mvc/Scripts/Angular/angular-resource.min.js",
        "Mvc/Scripts/ng-tags-input.min/ng-tags-input.min.js",
        "client-components/selectors/common/sf-services.js",
        "client-components/selectors/taxonomies/sf-flat-taxon-service.js",
        "client-components/fields/sf-fields.js",
        "client-components/fields/flat-taxon-field/sf-flat-taxon-field.js"
        ]
    }
    ```
2. In your **designerview-yourview.js** file, right before the definition of your custom view controller, place the following code snippet:

    ```Javascript
var designerModule = angular.module('designer');
angular.module('designer').requires.push('sfFlatTaxonField');
    ```

3. In your **DesignerView.YourView.cshtml** file, place the following tag where you want to render the **sfFlatTaxonField** directive:

    ``` html
<sf-flat-taxon-field sf-model="model.tags" sf-taxonomy-id="CB0F3A19-A211-48a7-88EC-77495C0F5374"></sf-flat-taxon-field>
    ```
