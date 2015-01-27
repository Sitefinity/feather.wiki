

For every frontend framework that _Feather_ supports, the system automatically creates a package that contains the following:
 - All templates for _Feather_ widgets
	Every template is fine-tuned to use the native classes for each framework. This means that each Feather widget has the look and feel of the framework you have selected.
 - Framework files (_CSS_, _JS_, fonts, etc.) 
	_Feather_ uses `npm` to load the specific framework and `GruntJS` to integrate the framework in the package, thus making the update process easier. If you are already familiar with the specific framework, you can start using the framework classes straight away, without the need to load the framework separately.
 - The grid system of the framework
	 The grid system is integrated with _Feather's_ layout widget templates. 

![Bootstrap layout widgets](Documentation/Images/bootstrap-layout-widgets.png)

_Feather_ framework packages are updated as soon as a new version of the supported frameworks is released.

### Supported frameworks
 - Bootstrap
  - Official site: <http://getbootstrap.com/>
  - GitHub repo: <https://github.com/twbs/bootstrap>
 - Foundation
  - Official site: <http://foundation.zurb.com/>
  - GitHub repo: <https://github.com/zurb/foundation>
 - Semantic UI
  - Official site: <http://semantic-ui.com/>
  - GitHub repo: <https://github.com/semantic-org>

### Install framework packages
Once you install the _Feather_ module, all _Feather_ packages are available for you to work with. 
For information about Feather module installation, see [Getting started](https://github.com/Sitefinity/feather/wiki/getting-started).

### Upgrade framework packages
You upgrade the framework packages in one of the following ways:

 - Via the NuGet repository by installing the _Telerik.Sitefinity.Feather_ or _Telerik.Sitefinity.Feather.StandAlone_ packages. 
For more information see [Sitefinity NuGet repository](http://nuget.sitefinity.com).
 - Via the GitHub repository
	Feather packages are open source. You can find the source files in the following GitHub repository: <https://github.com/sitefinity/feather-packages>. To get the latest packages versions, clone or download the repository and replace the `ResourcePackages` folder.
**NOTE**: In case you developed any custom widget templates, make sure you backup your `ResourcePackages` folder before performing an upgrade of the framework packages.

### Use another frontend framework
With Feather you can use your own frontend framework, different than the supported frameworks, listed above. To do so, create a new folder within the `ResourcePackages` folder that mirrors the structure of the framework packages that are included in _Feather_ by default. Once you create a `default.cshtml` file in `\ResourcePackages\%your-framework%\MVC\Views\Layouts`, Sitefinity automatically creates a new page template based on the `default.cshtml` file.
![New template example](Documentation/Images/new-template-example.png)