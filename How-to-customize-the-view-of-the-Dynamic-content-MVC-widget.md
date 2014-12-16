Feather enables you to alter the appearance of Dynamic content MVC widgets through their comprehensive set of properties. In some cases, however, you need to further customize the look of MVC built-in widgets. You may want to implement some custom logic on the template, for instance a drop-down menu.
Follow the steps below to customize the view of the Dynamic content MVC widget.

**PREREQUISITES**: Make sure you have created a Dynamic content type. For more information, see [Dynamic content types](http://www.sitefinity.com/documentation/documentationarticles/dynamic-content-types).

1.Open the [feather-widgets](https://github.com/Sitefinity/feather-widgets) GitHub repository and go to *Telerik.Sitefinity.Frontend.DynamicContent -> WidgetTemplates -> ContainerTemplates*.

2.Copy the  *ListTemplateContainer.cshtml* view.

Depending on whether you want to customize the List or Detail views, you can use *DetailTemplateContainer* or *ListTemplateContainer* views.

3.Open your SitefinityWebApp and locate the *MVC* folder.

4.Right-click on the *MVC* folder and create new *WidgetTemplates* folder.

5.Right-click on the *WidgetTemplates* folder and create new *ContainerTemplates* folder.

6.Paste the view copied from step 2. inside the *ContainerTemplates* folder.

7.Edit the template as shown below:

 ```
  <div class="text-muted">
       custom logic goes here ...
       @item.GetDateTime("PublicationDate", "dddd dd MMMM, HH:mm tt")
  </div>
 ```

**NOTE**: The new template will be available only for new dynamic content types. If you want to apply it for current dynamic content types, you need to regenerate the widget templates. Go to Administration -> Module builder and click your dynamic content type. Click the Finish button and in the dialog check the option to *Update widget templates as well* to as shown in the picture below:

![Image title](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/changeDynamicTemplate.JPG)

From now on when you open the list view of the dynamic content type - you will see the modified template.