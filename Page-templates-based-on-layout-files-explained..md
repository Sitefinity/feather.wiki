Two ways of basing a page template on a layout file exists:
## Explicit layout file selection.
New button was introduced inside the Template selector dialog which allows the user to choose external layout file found inside the project folder. Files can be of all types used by the View engines available in Sitefinity. 
## Layout files found by convention.
Templates can be based on layout by convention. The only thing that a user must do is to have a layout file with the same name as the template title inside the ~Mvc/Views/Layouts/ folder. All special characters in the title which are not acceptable characters for a file name must be replaced with _ in the layout file name. Again all extensions used by the registered inside Sitefinity view engines are allowed.
## Structure of the layout file.
### The layout file must contain well-formed html which includes:
* Using directive for the Telerik.Sitefinity.frontend.Mvc.Helpers namespace.
* A head tag with runat=”server” attribute. (the automatically addition of the runat=”server” attribute is under construction)
* A form tag with runat=”server” inside the body tag wrapping the entire content. (the automatically addition of the wrapper form tag is under construction)
* One content place holder which is done by using a helper method @Html.SfPlaceHolder(). The helper method accepts a name of the place holder as an optional parameter.

## Example for a simple base layout file using the Razor syntax. 
`@using Telerik.Sitefinity.Frontend.Mvc.Helpers
<!DOCTYPE html>
  <html xmlns="http://www.w3.org/1999/xhtml">
    <head runat="server">
      <title></title>
    </head>
    <body>
      <form runat="server" >
        @Html.SfPlaceHolder()
      </form>
    </body>
</html>
`