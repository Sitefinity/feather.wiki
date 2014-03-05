## Prerequisites
* Add a custom nuget feed in VisualStudio. Details: 
	1. In VS open Tools -> Options -> Package Manager -> Package Sources
	2. Add new package source: Name: FeatherPackages | Source: http://tpetrov.telerik.com:9090/nuget/

## Install Feather:
1. Create a blank Sitefinity installation using Sitefinity.exe (e.g. K:\DISTRIBUTIONS\Sitefinity\BUILDS\2014-03-05\7_0_5524_0_Code_Base-Feather_EXE )
2. Install the _Telerik.Sitefinity.Frontend nuget package_ (e.g. type the following command in the Package Manager Console "_Install-Package -Source FeatherPackages -Id Telerik.Sitefinity.Frontend -Version 7.0.5524.0_")
3. Put the following markup inside _SystemConfig.config_:
`<systemServices>
    <add title="Telerik.Sitefinity.Frontend" description="Telerik.Sitefinity.Frontend" moduleId="00000000-0000-0000-0000-000000000000" type="Telerik.Sitefinity.Frontend.Service.SitefinityService, Telerik.Sitefinity.Frontend" startupType="OnApplicationStart" name="Telerik.Sitefinity.Frontend" />
</systemServices>`