Every time when you add a new layout file inside the ~/Mvc/View/Layouts folder a pure Mvc page template will be generated with a title matching the layout file name. This will allow you to start using this template immediately and it will use the layout file by using the naming convention. If for some reason you then rename the layout file the convention with the page template will be broken and a new page template will be created. 

The same will happen if you add the layout file inside the layouts folder included in some package - ~/ResourcePackages/YourPackageName/Mvc/Views/Layouts. The template will follow the convention and will have a title which contains the package name followed by a dot and then the actual layout file name. 

If you delete the generated page template it won’t be generated again unless you delete and then re-add the layout file while having the Sitefinity instance up and running as a process. Another option is to manually create a pure Mvc page template which follows the naming convention, for example if you have a MyMvcLayout.schtml file the template must have a title MyMvcLayout and if the file is inside a package called MyPackage the template must be named MyPackage. MyMvcLayout. 

If you delete the layout file the generated page template will remain but won’t be based on anything. Later if you add a layout file which matches the naming convention for that template, an additional template won’t be generated and the previous template will be again using this layout.

If you have a package including multiple layouts, corresponding templates will be created for each of them automatically.
