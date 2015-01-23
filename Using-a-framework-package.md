After you install _Feather_ and select what framework to use for your website (_Bootstrap_, _Foundation_ or _SemanticUI_) you can start writing CSS in the package folder for the respective framework. Alternatively, you can duplicate the package folder of the framework and start working there. Please note, that this can affect the upgrade process later on, so make sure you check the [Upgrading a feather package](Using-a-framework-package#upgrading-a-feather-package) section of this article.

## Package structure
_Feather_ uses the _GruntJS_ infrastructure. _GruntJS_ is a _NodeJS_ based task runner that is used for automating the front end workflow. For more information see http://gruntjs.com/.
When generating the _Feather_ packages the task runner is used to compile _SASS_ files, minify _CSS_ and _JS_, create sprites and optimize images.

In order to take advantage of _GruntJS_ infrastructure, you need to go through the following steps:

1. Install _NodeJS_ <http://nodejs.org/>
2. Open up a command prompt or a bash terminal and go to the package folder (e.g. `/ResourcePackages/Bootstrap`)
3. Type `npm install` in order to install GruntJS and all other npm packages we're using
4. Type `grunt` to start watching for changes and run all GruntJS tasks

## Taking full advantage of the supported frameworks
The _Bootstrap_ and _Foundation_ source files are included in the _CSS_ generated for each framework package.
Due to their nature, _SemanticUI_ source files cannot be imported in another _CSS_.

The _Bootstrap_ and _Foundation_ sources are included in the `styles.sass` file, which is located in `/assets/src/sass`. If you open it you'll see an `@import` that looks like this:
`@import "../../../node_modules/bootstrap-sass/assets/stylesheets/bootstrap.scss";`

This includes the whole _Bootstrap_ framework. It also gives you a lot of flexibility. If you know exactly what _Bootstrap_ components you'll use in your website, you can include only their source files. That way the generated _CSS_ will be smaller.

_Bootstrap_'s source files are located in `/node_modules/bootstrap-sass/`.
_Foundation_'s source files are located in `/node_modules/zurb-foundation-5/`

## Overriding variables
By importing the source files of the frameworks, we can take advantage of using the variables they have exposed. Let's take Bootstrap for example. They have some useful variables that define the breakpoints for their responsive design features. Of course breakpoints can't be universal and depend very much on the design you have for your website. That's why it's a good think we can redefine these variables.

If you open the _variables.sass file in `\node_modules\bootstra-sass\assets\stylesheets\bootstrap` folder and search for `//== Media queries breakpoints` you'll see all of the breakpoint variables. Every variable is defined with the !default  tag. This is very useful, because it means that it will be defined **only if it hasn't already** been defined. 
This means that if we define variables with the same name in our SASS files, they will override Bootstrap's default variable values.


## Upgrading a front end framework
Upgrading _Bootstrap_, _Foundation_ or _SemanticUI_ is a straightforward process, because they are loaded as packages from _npm_. All installed _npm_ packages are listed in the `packages.json` file, which is in the root of every _Feather_ package folder. If you open the `package.json` file of the _Bootstrap_ package you can see its version, for example: _3.3.1_. 

If a new version of _Bootstrap_ is released, you can choose between the following options: 

1. Run `npm update`, while you are in the root folder of the package
2. Open the `package.json` file, change the package version manually and then run `npm install` in  the console

## Upgrading a feather package

1. Via NuGet - By installing the _Telerik.Sitefinity.Feather_ or _Telerik.Sitefinity.Feather.StandAlone_ package. For more information see the [Sitefinity NuGet repository](http://nuget.sitefinity.com).  
**NOTE**: If you choose to upgrade via _NuGet_, you need to work in a separate folder (i.e. not directly in `Bootstrap`, `Foundation` or `SemanticUI`), because the upgrade process can overwrite your changes. Make sure you create a backup of your custom templates.
2. Via the GitHub repository - _Feather_ is an open source project, which means you can see the code changes for every release and apply them manually
Whenever there is a new release, we're publishing a what's new list on GitHub - https://github.com/Sitefinity/feather-packages/releases. 
You can also see all the commits in the feather-packages repository - https://github.com/Sitefinity/feather-packages/commits/master.


