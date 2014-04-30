Please, note that the Feather project is still under development and is not intended for commercial use. The intention behind this version is to receive feedback and create the needed infrastructure changes to support external UI frameworks. Please, use it for review and testing purposes only.

Instructions how to install the Feather project are below.

## Prerequisites
Add a custom nuget feed in VisualStudio:
* In VS open Tools -> Options -> Package Manager -> Package Sources
* Add new package source: Name: FeatherPackages | Source: http://nuget.sitefinity.com/nuget

## Install Feather
1. Create a blank Sitefinity installation using Sitefinity.exe 
2. Install a _Telerik.Sitefinity.Frontend_ nuget package. For instance you can type the following command in the Package Manager Console:
`Install-Package -Source FeatherPackages -Id Telerik.Sitefinity.Feather`
3. Open the AssemblyInfo.cs file inside the SitefinityWebApp project and add the following line at the bottom: `[assembly: ControllerContainer]`
4. Put the following markup inside _SystemConfig.config_:
```xml
<systemServices>
    <add title="Telerik.Sitefinity.Frontend" 
         description="Telerik.Sitefinity.Frontend" 
         moduleId="00000000-0000-0000-0000-000000000000"   
         type="Telerik.Sitefinity.Frontend.FrontendService, Telerik.Sitefinity.Frontend" 
         startupType="OnApplicationStart" 
         name="Telerik.Sitefinity.Frontend" />
</systemServices>
```
