### Why this project exist?

Sitefinity Feather introduces a modern, convention-based, mobile-first UI framework for Telerik Sitefinity CMS. Feather is most useful for frontend developers and provides easy, fast, and intuitive methods for developing UI components. 

For additional information on Feather you can find [here](http://projectfeather.sitefinity.com).

### Is Feather stable?

The current implementation of Feather is not final since it is still subject to modifications, as well as breaking API changes Therefore, Feather is not to be used in production yet. 

We are planning very tide release schedule so stay updated. You can see information about our roadmap [here](http://projectfeather.sitefinity.com/).

### What are the Feather prerequisites?

Feather is designed to work on top of Telerik Sitefinity CMS. Therefore, it has the same [prerequisites as Sitefinity CMS](http://www.sitefinity.com/documentation/documentationarticles/installation-and-administration-guide/install-sitefinity/system-requirements-).

### How do I get started?

Once you have Telerik Sitefinity CMS on your machine, you can follow the instructions for [installing Feather](https://github.com/Sitefinity/feather/wiki/Getting-Started).

### Which external UI frameworks can I use with Feather?

Sitefinity Feather provides frontend packages based on [Bootstrap](http://getbootstrap.com/components/), [Foundation](http://foundation.zurb.com/), and [SemanticUI](http://semantic-ui.com/) frameworks out-of-the-box. All other frontend frameworks are also supported. 

### Which MVC mode does Feather support – classic, pure, hybrid, or other?

Feather officially supports Pure MVC mode. In this mode you can benefit from Feather’s power for building layout templates and using the frontend package concept. After installing Feather you can also create pages in hybrid mode just as you did before - Feather is compatible with the existing Sitefinity functionality.

### I think I found a bug! What should I do?

Feather is hosted on GitHub and we provide support for it through the “Issues” feature of GitHub. All issues and requests related to Feather are handled by the teams working on the project.

### I am a Frontend developer – do I need deep knowledge on Sitefinity to work with Feather?

In Feather, you use a new convention-based approach for packaging your CSS, images, widget templates, layout templates, and master templates - all in one package. Feather also provides sample Bootstrap, Foundation, and SemanticUI packages ready for you to use and customize. With Feather, all widgets come with enabled by default responsive design and any frontend developer can handle the whole markup of the page by only editing the files inside the package.

Thus, you, as a frontend developer, only need basic knowledge for creating and editing pages and page templates in Sitefinity to use Feather.


### I dragged and dropped the new widgets on a page but they are not styled. What should I do?

By default, Feather does not base your page on any frontend framework. This way you do not need to remove the stylesheets that you do not want to use. 

To benefit from the frontend packages, you need to base a page on a page template and that template to be based on a specific frontend package.

### Are you going to abandon or remove the current WebForm-based widgets?

No. Feather includes a Toolbox Manager module that enables you to choose the widgets you want to use and how you want to use them. Sitefinity maintains the feature parity between WebForm widgets and new MVC widgets going forward.

### Is this an official Telerik Sitefinity project or a pet project?

Project Feather is an official Telerik Sitefinity project featuring two working teams (10 people). However, to facilitate our work, until the RTM release in September 2014, Project Feather will not be supported through official Sitefinity channels or follow the Sitefinity release schedule. It will very much be a product on its own.

### Why open source?

There are several reasons for this. As frontend work is related to heavy customizations, we aim at enabling you to fork Project Feather and use it the way you need to use it. We also want you to see how we approach front-end development and expose what we think are best practices. Finally, while we do not expect or rely on you to contribute, we will be more than happy to review and accept pull requests.

### How will you support Project Feather?

Project Feather will be hosted on Github and we will be providing support through the “Issues” feature of Github. It will be supported by the teams working on the project.

### Why is this a separate project and not just released as part of Sitefinity 7.2?

Unsurprisingly, about 90% of all customizations in Sitefinity are related to frontend development. Knowing how heavily Sitefinity is customized in this area, we wanted to get the community involved. This is one of the big reasons we are making it open source. We want the project direction to be largely driven by the people using Sitefinity on daily basis. We want you to see what are we doing and to have a say in the direction we take.

### How to create custom widget with Feather?

Apart from the built-in widgets Feather provides the capability to create your own custom widget. For more information, see [How to create Hello World MVC widget in separate assembly](https://github.com/Sitefinity/feather/wiki/How-to-create-%E2%80%9CHello-World%E2%80%9D-MVC-widget-in-separate-assembly).

### What are the Feather packages and how to use them?

Feather provides the ability to base your design on one of the most popular Css/Front-end frameworks like Bootstrap, Foundation, SemanticUI, etc. This is achieved by the introduction of resource packages. For more information, see [Feather resource packages](https://github.com/Sitefinity/feather/wiki/Feather-resource-packages).

