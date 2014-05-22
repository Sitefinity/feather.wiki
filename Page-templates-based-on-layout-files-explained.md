Users can base a page template on an existing layout file by using convention. This can be achived by placing a layout file with the same name as the template title inside the ~/Mvc/Views/Layouts/ folder. All special characters in the title which are not acceptable characters for a file name must be replaced with _ in the layout file name. Again all extensions used by the registered inside Sitefinity view engines are allowed.
## Structure of the layout file.
### The layout file must contain well-formed html which includes:
* Using directive for the Telerik.Sitefinity.frontend.Mvc.Helpers namespace.
* Document type tag: <!DOCTYPE html>
* Head tag.
* Body tag. 
* One content place holder inside the body tag which is done by using a helper method @Html.SfPlaceHolder(). The helper method accepts a name of the place holder as an optional parameter.

## Example for a simple base layout file using the Razor syntax. 
    @using Telerik.Sitefinity.Frontend.Mvc.Helpers
    <!DOCTYPE html>
      <html xmlns="http://www.w3.org/1999/xhtml">
        <head>
          <title></title>
        </head>
        <body>
          @Html.SfPlaceHolder()
        </body>
    </html>
