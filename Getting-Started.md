Please, note that the Feather project is still under development and is not intended for commercial use. The intention behind this version is to receive feedback and create the needed infrastructure changes to support external UI frameworks. Please, use it for review and testing purposes only. Also, please note that currently Feather supports only Sitefinity 7.0.5103.0

Instructions how to install the Feather project are below.


## Prerequisites
*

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
5. If after runing your wbesite you get errors related to difference int he version of Sitefinity that you use and the assemblies in the Feather project please add the following binding redirects in your web.config file (replace ****.* with your specific version):
```
 <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="Telerik.Sitefinity" publicKeyToken="b28c218413bdf563" culture="neutral" />
        <bindingRedirect oldVersion="7.0.5100.0" newVersion="7.0.****.*" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Telerik.Sitefinity.Model" publicKeyToken="b28c218413bdf563" culture="neutral" />
        <bindingRedirect oldVersion="7.0.5100.0" newVersion="7.0.****.*" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Telerik.Sitefinity.Utilities" publicKeyToken="b28c218413bdf563" culture="neutral" />
        <bindingRedirect oldVersion="7.0.5100.0" newVersion="7.0.****.*" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="Telerik.Sitefinity.Services.Events" publicKeyToken="b28c218413bdf563" culture="neutral" />
        <bindingRedirect oldVersion="7.0.5100.0" newVersion="7.0.****.*" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>

```