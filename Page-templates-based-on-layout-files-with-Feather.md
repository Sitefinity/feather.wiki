Feather provides you with a powerful way to add new page templates in MVC. 

Every time, when you add a new layout file inside the _~/MVC/View/Layouts_ folder, Feather generates a pure MVC page template with a title matching the layout file name. This way you can immediately start using this template, which is based on the layout file. 

__NOTE__: The template and the layout file are connected via the naming convention.
If you rename the layout file the relationship with the page template will be broken and a new page template will be created.

Another way to create page templates is to use packages. Packages are suitable for cases when you want to base your templates on front-end frameworks like: [Bootstrap](http://getbootstrap.com/), [SemanticUI](http://semantic-ui.com/) etc. For more information on packages, see [How to use a resource from a package](https://github.com/Sitefinity/feather/wiki/How-to-use-a-resource-from-a-package) In order to use it you need to add the package to the _ResourcePackages_ folder of your project. The same will happen if you add the layout file inside the layouts folder included in some package - _~/ResourcePackages/YourPackageName/Mvc/Views/Layouts_. The template will follow the convention and will have a title which contains the package name followed by a dot and then the actual layout file name. For example Bootstrap package has the _default.cstml_ created by default which creates the Bootstrap.default page template in Sitefinity:

 ![Layout folder structure](https://raw.githubusercontent.com/Sitefinity/feather/master/Documentation/Images/LayoutFolderStructure.jpg)

See the Bootstrap package from the [feather-packages repository](https://github.com/Sitefinity/feather-packages/tree/master/Bootstrap) for a sample.

__NOTE__: If the _ResourcePackages_ folder doesn't contain any packages, widget templates will be loaded from Feather or from the MVC folder of _SitefinityWebApp_ (if this folder contains files with names, matching the naming convention). Templates from the source of Feather have lowest loading priority. Templates in the MVC folder of _SitefinityWebApp_ are with higher priority, and templates from a package have highest loading priority.


If you delete the generated page template it won’t be generated again unless you delete and then re-add the layout file while having the Sitefinity instance up and running as a process. Another option is to manually create a pure MVC page template which follows the naming convention. For example if you have a _MyMvcLayout.chtml_ file the template must have a title _MyMvcLayout_ and if the file is inside a package called _MyPackage_ the template must be named _MyPackage.MyMvcLayout_.

If you delete the layout file the generated page template will remain but won’t be based on anything. Later if you add a layout file which matches the naming convention for that template, an additional template won’t be generated and the previous template will be again using this layout.

If you have a package including multiple layouts, corresponding templates will be created for each of them automatically.