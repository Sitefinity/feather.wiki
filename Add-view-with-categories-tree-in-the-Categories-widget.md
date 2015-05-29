The *Categories* widget comes with only one view that shows all available categories as a flat list.  
The following article demonstrates how to create a view that displays a tree which preserves the hierarchy of the categories.

###  Prerequisites
You must check how the [*Categories* widget](https://github.com/Sitefinity/feather/wiki/MVC-Categories-widget) works.

## Configure the Categories widget  
To enable hiearachy mode of the *Categories* widget, perform the following:  

1. Click *Edit* in the upper right corner of the widget  
2. After the widget designer is shown, click *Advanced* button  
3. In the field **FlattenHierarchy** enter **False**  

**Note:** After setting this option to *False*, the widget will start performing additional call to the database for each taxon in order to retrieve his children. This may decrease the performance of the widget for a very large taxonomy.

## Add the new view
To add a new view to the widget, perform the following:  

1. Create a new file called *HierarchicalTaxonomy.[YourViewName].cshtml* in the folder *~/Mvc/Views/HierarchicalTaxonomy/*  
2. Click *Edit* in the upper right corner of the widget  
3. Click on the *Settings* tab  
4. From the *Template* drop down select the newly added view  

## Implement the new view

The model provided to the view contains a *Taxa* collection of objects of type *Telerik.Sitefinity.Frontend.Taxonomies.Mvc.Models.TaxonViewModel*. Such objects contains a *SubTaxa* collection that contains the child taxa.  

Our view recursively renders each level of children.


```C#

```