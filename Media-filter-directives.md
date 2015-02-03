The image selector has UI for filtering by parent library, author, date, tag, category etc. The UI for each of these filters is rendered by a specific directive. These directives are bound to a complex filter object in the image selector that is passed to the media service in order to get filtered items. This complex object is populated by scope attribute **sf-model** and has the following structure:

```JavaScript
    var MediaFilter = function () {
            // Query that is typed by a user in a text box.
            this.query = null;

            // RecentItems, OwnItems or AllLibraries
            this.basic = null;

            // Parent id
            this.parent = null;

            // Number of days since modified
            this.date = null;

            // Filter by any taxon
            this.taxon = function () {
                //Id of the taxonomy
            	this.id = null;

                //Name of custom field that contains the taxonomy
            	this.field = null; 

            	this.composeExpression = function () {…};
            };

	    // Returns filter expression that will be provided to the media service
            this.composeExpression = function () {…};
        };

```

By understanding how the media filter directives work you could easily customize the behavior of the image selector.

## sfMediaBasicFilters

This directive does not have a default template since the appearance will differ for each media type. When it is used a *sf-template-url* attribute has to be set. In the image selector the following template is set: *client-components/selectors/media/sf-image-basic-filters.html*.

```HTML
   <span sf-media-basic-filters ng-model="filterObject" sf-template-url="client-components/selectors/media/sf-image-basic-filters.html"></span>
```

## sfMediaFlatTaxonFilter

The media flat taxon filter can be used to set filter for any flat taxonomy like Tags. If your site has custom flat taxonomies you could add additional sf-media-flat-taxon-filter with the appropriate attributes:

- **sf-title** : Text that is displayed above the taxons;
- **sf-taxonomy-id** : Id of the custom taxonomy;
- **sf-field** : Name of the custom field that contains the taxons;

```HTML
   <span sf-media-flat-taxon-filter ng-model="filterObject" sf-taxonomy-id="CB0F3A19-A211-48a7-88EC-77495C0F5374" sf-title="Tags" sf-field="Tags"></span>
```

##sfMediaHierarchicalTaxonFilter

The hierarchical taxon filter can be used to set filter by both custom and built-in hierarchical taxonomies (like Categories). To filter by custom taxonomies add additional sf-media-hierarchical-taxon-filter with the following attributes:
 
- **sf-title** : Text that is displayed above the taxons;
- **sf-taxonomy-id** : Id of the custom taxonomy;
- **sf-field** : Name of the custom field that contains the taxons;

```HTML
   <span sf-media-hierarchical-taxon-filter sf-model="filterObject" sf-taxonomy-id="E5CD6D69-1543-427b-AD62-688A99F5E7D4" sf-title="Categories" sf-field="Category"></span>
```

## sfLibraryFilter

The library filter directive is used to configure the filter object in order to display media from a specific library. It gets libraries for the specified media type in **sf-media-type** attribute.

```HTML
   <span sf-library-filter ng-model="filterObject" sf-media-type="images"></span>
```