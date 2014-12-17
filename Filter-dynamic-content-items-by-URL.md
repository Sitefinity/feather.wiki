With the support of Hierarchical Dynamic Modules, Feather provides ability to filter the dynamic content items by their parents. The following tutorial gives step-by-step explanation how to filter dynamic content items by their parent via the URL when using Feather. 

In the following tutorial you will create the relationship between *Countries* , *Cities* and  *Hotels*. See [Travelling Agency tutorial](http://www.sitefinity.com/documentation/documentationarticles/tutorial-create-travelling-agency-site) for how to create the module and its content types. Once you install the Dynamic module, a coresponding Section will be created in the Toolboxes.config with both Standard and MVC widgets reflecting the names of the content types.

For example:

For module with name Travelling Agency, section with name Travelling Agency is created. For Countries dynamic content type, two widgets are automatically added to the toolbox section - Countries and Countries MVC.

1. Create new page with name **Cities** and drag and drop the **Cities MVC** widget on the page. The widget must look similar to the image below:

![Cities](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/CitiesMVC.JPG)

2.Click the **Edit** button to open the widget designer.

3.From the Content tab select *From currently open country* radio button and Save. 

As a result the widget designer changes and notifies you that Cities will be displayed from currently open Countries:

![Cities Designer](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/CitiesDesigner.JPG)

You can also select the countries to filter by using the dynamic item selector from the *From selected countries only...* radio button. For more information, see [Use the dynamic item selector](https://github.com/Sitefinity/feather/wiki/Use-a-dynamic-items-selector).

4.Publish the page and view it on the frontend.

As a result you will see an empty list. 

You can manage whether to see the whole list of items when no country is specified in the url or an empty list. This is handled by the **ShowListViewOnEmpyParentFilter** property in the Advanced/Model designer view. The default value is "False".

5.Add a name of a country in the url to filter the cities by country. For example:

**http://domain:xxx/cities/bulgaria**

You will receive a list of all the cities for Bulgaria. 

When you click on an item title, by default you are redirected to the details view of the item:

 ![City Detail View](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/CityDetailView.JPG)

To control whether to open the detail view when clicking on the title you use the **ListMode** property in the Advanced/Model view of the widget designer. The default value is "False" which means that detail view will be opened.

You can also display a list of dynamic content items and highlight the selected one from the url following the step-by-step explanation in [this tutorial](https://github.com/Sitefinity/feather/wiki/Highlight-filtered-dynamic-content-items-by-URL).



