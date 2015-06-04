The *Categories* widget comes with only one view that shows all available categories as a flat list.  
The following article demonstrates how to create a view that displays a tree which preserves the hierarchy of the categories.

![Categories tree](Documentation/Images/categoriesTree.PNG)

###  Prerequisites
You must check how the [*Categories* widget](https://github.com/Sitefinity/feather/wiki/MVC-Categories-widget) works.

## Configure the Categories widget  
To enable hiearachy mode of the *Categories* widget, perform the following:  

1. Click *Edit* in the upper right corner of the widget  
2. In *Which categories to display?* select one of the following options:
    * Top level categories only
    * All categories under particular category...
    * Only categories used by content type...  
3. Click on the *Advanced* button 
4. In the field **FlattenHierarchy** enter **False**  

    **Note:** After setting this option to *False*, the widget will start performing additional call to the database for each taxon in order to retrieve its children. This may decrease the performance of the widget for a very large taxonomy.  

5. Click on the *Save* button

## Add the new view
To add a new view to the widget, perform the following:  

1. Create a new file called *HierarchicalTaxonomy.[YourViewName].cshtml* in the folder *~/Mvc/Views/HierarchicalTaxonomy/*  
2. Click *Edit* in the upper right corner of the widget  
3. Click on the *Settings* tab  
4. From the *Template* drop down select the newly added view  

## Implement the view

The model provided to the view contains a *Taxa* collection of objects of type *Telerik.Sitefinity.Frontend.Taxonomies.Mvc.Models.TaxonViewModel*. Such objects contains a *SubTaxa* collection that contains the child taxa.  

Our view recursively renders each level of children.


```C#

@model Telerik.Sitefinity.Frontend.Taxonomies.Mvc.Models.TaxonomyViewModel

@using Telerik.Sitefinity.Frontend.Taxonomies.Mvc.Models;

<div class="@Model.CssClass dropdown">
    <ul>
        @foreach (var taxon in Model.Taxa)
	    {
            @RenderTaxaRecursive(taxon);
	    }
    </ul>
</div>

@helper RenderTaxaRecursive(TaxonViewModel taxon)
{
    @:<li>
        if (taxon.SubTaxa.Count > 0)
	    {
		     <a data-sf-toggle class="sf-closed"></a>
	    }

	    <a href="@taxon.Url"><span>@taxon.Title</span></a>

        if (Model.ShowItemCount)
        {
            <span>@Html.Raw(string.Format("({0})", taxon.Count))</span>
        }

        <br />
    
        if (taxon.SubTaxa.Count > 0)
        {
            @:<ul data-sf-submenu class="sf-submenu sf-closed">
                foreach (var childTaxon in taxon.SubTaxa)
                {
                    @RenderTaxaRecursive(childTaxon);
                }
            @:</ul>
        }
    @:</li>
}
```

We add buttons marked with the attribute *data-sf-toggle* to expand and collapse the inner categories. Each sublist of categories is marked with the attribute *data-sf-submenu*.  

This attributes will helps us to implement the expanding/collapsing functionality with JavaScript.  

The following JavaScript code could be inserted directly into the view's file.  

```javascript

<script>
    // Attach click evets to all toggle buttons.
    var nodes = document.querySelectorAll('a[data-sf-toggle]');

    for (var i = 0; i < nodes.length; i++) {
        nodes[i].addEventListener("click", function () {
            var submenu = findSubMenu(this);

            if (!submenu) return false;

            // Change the toggle classes of the buttons and the submenu.
            toggleElement(submenu);
            toggleElement(this);
        });
    }

    // Searches for submenu on the same level as the given element.
    function findSubMenu(node) {
        var sibling = node.nextSibling;
        while (sibling.nodeType !== 1 || !sibling.hasAttribute("data-sf-submenu")) {
            sibling = sibling.nextSibling;
        }

        return sibling || null;
    }

    // Hides the element if it is visible and vice versa.
    function toggleElement(node) {
        if (hasClass(node, "sf-opened")) {
            replaceClass(node, "sf-opened", "sf-closed");
        }
        else if (hasClass(node, "sf-closed")) {
            replaceClass(node, "sf-closed", "sf-opened");
        }
    }

    // Checks if the element has the given class.
    function hasClass(node, className) {
        return node.className.match(new RegExp("(?:^|\\s)" + className + "(?!\\S)"));
    }

    // Replaces the given old class with the new one in the element.
    function replaceClass(node, oldClass, newClass) {
        node.className =
           node.className.replace(new RegExp("(?:^|\\s)"+ oldClass +"(?!\\S)"), (" " + newClass));
    }
</script>

```

We are attaching a click event handler to each expand/collapse button and we are adding and removing CSS classes to the buttons and the sublists in order to show/hide them.  

The following CSS code will format the tree and will apply styles to the expand buttons and the sublists of categories. It could be inserted in the view's file too.

```css
<style>
    ul.sf-submenu {
        margin-left: 20px;
    }

    ul.sf-opened {
        display: block;
    }
    ul.sf-closed {
        display: none;
    }

    a.sf-opened:before {
        content: "-";
        color: black;
    }
    a.sf-closed:before {
        content: "+";
        color: black;
    }
</style>
```