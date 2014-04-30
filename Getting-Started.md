The feather project is still under development and it is not for commercial usage. As a CTP release the project is in a state suitable only for testing purposes.

## Prerequisites
Add a custom nuget feed in VisualStudio. Details: 
1. In VS open Tools -> Options -> Package Manager -> Package Sources
2. Add new package source: Name: FeatherPackages | Source: http://nuget.sitefinity.com/nuget

## Install Feather
1. Create a blank Sitefinity installation using Sitefinity.exe 
2. Install a _Telerik.Sitefinity.Frontend_ nuget package. Note that version of the nuget package should be the same as the version of Sitefinity. For instance you can type the following command in the Package Manager Console:
`Install-Package -Source FeatherPackages -Id Telerik.Sitefinity.Frontend -Version 7.0.5621.0`
3. Put the following markup inside _SystemConfig.config_:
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
4. Open the AssemblyInfo.cs file inside the SitefinityWebApp project and add the following line at the bottom:
```C#
[assembly: ControllerContainer]
```