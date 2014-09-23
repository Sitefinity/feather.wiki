If your controller has an action named **ListByTaxon** with first parameter Telerik.Sitefinity.Taxonomies.Model.**ITaxon** then Feather will invoke this action if a category or a tag matches the URL segment after the page URL.

You can optionally have a second parameter of type **int?** that is inteded to be used for paging.

Here is a declaration that follows this convention:

```csharp
    public ActionResult ListByTaxon(ITaxon taxonFilter, int? page)
```

Feather will try to match a category first and then fallbacks to tags. When an item matches the action is invoked with the matching taxon.

Here is a sample implementation where NewsItems will be filtered:

```csharp
    public ActionResult ListByTaxon(ITaxon taxonFilter)
    {
        var manager = NewsManager.GetManager();
        
        string fieldName;
        if (taxon.Taxonomy.Name == "Categories")
            fieldName = taxon.Taxonomy.TaxonName;
        else
            fieldName = taxon.Taxonomy.Name;
            
        var items = manager.GetNewsItems()
            .Where(n => n.GetValue<IList<Guid>>(fieldName).Contains(taxon.Id));;
        
        return View(items);
    }
```