### 0 Prerequisites
1. Sitefinity 8.0
2. Visual Studio 2010, 2012 or 2013

### 1 Install Feather Module in Sitefinity
1. Go to Administration -> Modules & Services  
1. Find Feather module, click its actions link and then click Install.

### 2 Install the latest version (optional)
Since Feather is released weekly, the version shipped with Sitefinity that you just activated is already out of date. You can install the latest version from Sitefinity public nuget feed:  

##### 2.0 Delete old ResourcePackages
1. Go to the root folder of your Sitefinity web application  
2. Locate folder _ResourcePackages_ and delete it  

##### 2.1 Add a custom nuget feed in VisualStudio
1. In VS open Tools -> Options -> NuGet Package Manager -> Package Sources  
2. Add new package source: Name: Sitefinity NuGet Repository | Source: http://nuget.sitefinity.com/nuget

##### 2.2 Install Feather Nuget package
1. Open your Sitefinity project in Visual Studio
2. Right-click SitefinityWebApp -> Manage Nuget Packages.. -> Sitefinity Nuget Repository
3. Install package **Telerik.Sitefinity.Feather**

##### 2.3 Update Assembly Info
1. Open the AssemblyInfo.cs file and add the following code line (If it doesn't already exist):
using Telerik.Sitefinity.Frontend.Mvc.Infrastructure.Controllers.Attributes;
[assembly: ControllerContainer] 
2. Build your project

### 3 Verify the installation
1. Go to **Pages** in Sitefinity backend and click "Create a page".
2. Click on **Select another template** button.
3. If Feather was successfully installed, you should see 3 new templates in the "Custom templates" section - Bootstrap.default, SemanticUI.default and Foundation.default

### 4 What's next?
1. Start working with [widgets and widget templates](Work-with-widget-templates) or explore other topics related to [[Frontend development]]
2. Create a [Hello World widget](Create-a-“Hello-World”-MVC-widget-in-a-separate-assembly) or explore other topics related to [[MVC Widgets Development]]


### 5 Other
##### For developing standalone components
If you want to develop widgets in a non-Sitefinity project you need to install **Telerik.Sitefinity.Feather.Standalone** nuget package. The difference to the regular Feather package is that the standalone has a dependency to Telerik.Sitefinity.All. 

##### Feather with Sitefinity 7.3
The latest Feather that supports Sitefinity v7.3 is 1.1.110.0. We continuously improve Sitefinity's extensibility to enable us to implement greater features for Feather. Because of this usually the latest Feather requires the latest official version of Sitefinity.

##### Troubleshooting
If your Sitefinity version is higher than 8.0.5700 and you installed Feather as a nuget package, it is possible that you'll encounter some errors. For more details, please see the [Troubleshooting Guide](Troubleshooting-Guide)