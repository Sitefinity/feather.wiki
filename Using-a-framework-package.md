So you've installed Feather and have choosen what framework to use for your website. What now?

You can start writing CSS write away in the package folder or you could duplicate the package folder and start working in the new folder. This can affect the way you proceed with upgrading the package later on, so make sure you don't skip the Upgrading a feather package section of this article.


## Package structure
By default we provide you with a GruntJS infrastructure already set up. If you haven't used GruntJS, you can read more about it here - http://gruntjs.com/. Basically, GruntJS is a NodeJS based task runner that is used for automating the front end workflow.
For the Feather packages, we use it to compile SASS files, minify CSS and JS, create sprites and optimize images.

The good news is that you get all of this already built in the package.

If you want to take advantage of this, you should go through the following steps:

1. Install NodeJS <http://nodejs.org/>
2. Open up a command prompt or a bash terminal and go to the package folder (e.g. `/ResourcePackages/Bootstrap`)
3. Type `npm install` in order to install GruntJS and all other npm packages we're using
4. Type `grunt` to start watching for changes and run all GruntJS tasks



## Taking full advantage of the supported frameworks
For the Bootstrap and Foundation packages we include the source files of these frameworks in the CSS we generate for the package. 

Unfortunately, SemanticUI's source files can't be imported in another CSS.

The Bootstrap and Foundation sources are included in the `styles.sass` file, which is located in `/assets/src/sass`. If you open it you'll see an `@import` that looks like this:
`@import "../../../node_modules/bootstrap-sass/assets/stylesheets/bootstrap.scss";`

This includes the whole Bootstrap framework. It also gives you a lot of flexibility. If you know exactly what Bootstrap components you'll use in your website, you can include only their source files. That way the generated CSS will be smaller.

Bootstrap's source files are located in `/node_modules/bootstrap-sass/`.
Foundation's source files are located in `/node_modules/zurb-foundation-5/`

## Overriding variables
By importing the source files of the frameworks, we can take advantage of using the variables they have exposed. Let's take Bootstrap for example. They have some useful variables that define the breakpoints for their responsive design features. Of course breakpoints can't be universal and depend very much on the design you have for your website. That's why it's a good think we can redefine these variables.

If you open the _variables.sass file in `\node_modules\bootstra-sass\assets\stylesheets\bootstrap` folder and search for `//== Media queries breakpoints` you'll see all of the breakpoint variables. Every variable is defined with the !default  tag. This is very useful, because it means that it will be defined **only if it hasn't already** been defined. 
This means that if we define variables with the same name in our SASS files, they will override Bootstrap's default variable values.


## Upgrading a front end framework
Upgrading Bootstrap, Foundation or Semantic UI is an easy task, because we load them as packages from npm. All installed npm packages are listed in the `packages.json` file, which is in the root of every feather package folder. If you open the `package.json` file of the Bootstrap package you'll see the version (3.3.1 at the time of writing). 
If a new version has been released by Bootstrap you have two options: 

1. Run `npm update`, while you are in the root folder of the package
2. Open the `package.json` file, change the package version manually and then run `npm install` in  the console

## Upgrading a feather package

Upgrading a Feather package can be a tricky thing. 
There are several ways of approaching this.

1. Automatically via NuGet - if you choose to upgrade via NuGet, you have to work in a separate folder (i.e. not directly in `Bootstrap`, `Foundation` or `SemanticUI`), because the upgrade will overwrite your changes
2. Manually - Feather is an open source project, which means you can see the code changes for every release and apply them manually
Whenever there is a new release, we're publishing a what's new list on GitHub - https://github.com/Sitefinity/feather-packages/releases. 
You can also see all the commits in the feather-packages repository - https://github.com/Sitefinity/feather-packages/commits/master.
