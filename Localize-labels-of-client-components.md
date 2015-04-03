The client components in Feather provide full support for localization and allows you to configure the localizable resources through resource files. In order to localize the data for a client component follow these steps:

1. Create resource file as explained [here]( http://www.sitefinity.com/documentation/documentationarticles/developers-guide/how-to/how-to-create-a-jobs-module/localization).

2. The client component's template extension must be _.sf-cshtml_.

3. Use the following code in the template for the localizable resource data:

  ```Html  
  <h3>@(Res.Get<ClientComponentsResources>().NewsSelectorHeader)</h3>  
  ```  

You still can use _.html_ extension for your client component template but the localization of the labels will not be available.