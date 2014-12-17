By default when you filter the dynamic content items by URL, the list is showing only items that satisfy the filter condition. For more information, see[ Filter dynamic content items by URL](https://github.com/Sitefinity/feather/wiki/Filter-dynamic-content-items-by-URL). However in some cases you may want to show the whole list of items, but highlight the ones that satisfy the filter conditions. The following tutorial will show you the steps to achieve the scenario.

1.Open to the Countries MVC widget designer and make sure the **ListMode** property in the Advanced/Model is set to "True".

2.From the navigation menu in the backend of Sitefinity go to Design>Widget templates and find the template that is used by the widget in List view mode. 

For example the List widget designer for the Countries MVC control is **List.Country**. 

3.Add the following code in the template to highlight the filtered dynamic content items:

 ```html

@model DynamicContent.Mvc.Models.DynamicContentListViewModel

@using DynamicContent.TemplateGeneration.Fields.Helpers;
@using Telerik.Sitefinity;
@using Telerik.Sitefinity.Data.ContentLinks;
@using Telerik.Sitefinity.Frontend.Mvc.Helpers;
@using Telerik.Sitefinity.Frontend.Mvc.Models;
@using Telerik.Sitefinity.Web.DataResolving;
@using Telerik.Sitefinity.Model.ContentLinks;
@using Telerik.Sitefinity.Modules.Pages;

@Html.Script(ScriptRef.JQuery)

<link rel="stylesheet" href='@Url.WidgetContent("//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css")' type="text/css" />
<script src="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/js/bootstrap.min.js"></script>

<div class="@Model.CssClass">
    <ul class="list-unstyled">
        @foreach (dynamic item in Model.Items)
        {
            <li @Html.InlineEditingAttributes(Model.ProviderName, Model.ContentType.FullName, (Guid)item.Id)>

          <!-- custom code that highlights the filtered dynamic content items -->
              @if (Model.SelectedItem == item.DataItem)
              {
                   <h3>SELECTED</h3>
              }
         <!-- end of custom code -->

                <h3 class="sfitemTitle sftitle">
                    @if (ViewBag.OpenInSamePage)
                    {
                        <a href="@(ViewBag.CurrentPageUrl + item.ItemDefaultUrl)">
                            @item.Name
                        </a>
                    }
                    else
                    {
                        <a href="@HyperLinkHelpers.GetDetailPageUrl(item, ViewBag.DetailsPageId)">
                            @item.Name
                        </a>
                    }
                </h3>
                <div class="text-muted">
                    @(((DateTime)item.PublicationDate).ToSitefinityUITime().ToString("MMM d, yyyy, HH:mm tt"))
                </div>
            </li>
        }
    </ul>

    @if (Model.ShowPager)
    {
        @Html.Action("Index", "ContentPager", new { currentPage = Model.CurrentPage, 
                        totalPagesCount = Model.TotalPagesCount.Value, 
                        redirectUrlTemplate = ViewBag.RedirectPageUrlTemplate })
    }

</div>

 ```

4.Save the template.

5.Open the Countries page on the frontend and add a country in the url:

http://domain:XXX/countries/bulgaria/

As a result you will see all the countries but Bulgaria is highlighted:

![Highlighted countries](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/HighlightedCountries.JPG)
