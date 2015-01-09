If you are using Sitefinity 7.2 or want to upgrade to the latest version of Feather, you need to install Feather from the Sitefinity's public package repository.
## Add a custom nuget feed in VisualStudio:
1. In VS open Tools -> Options -> NuGet Package Manager -> Package Sources
2. Add new package source: Name: Sitefinity NuGet Repository | Source: http://nuget.sitefinity.com/nuget

##Install Feather Nuget package
1. Open your Sitefinity project in Visual Studio
2. Right-click SitefinityWebApp -> Manage Nuget Packages.. -> Sitefinity Nuget Repository
3. Install package **Telerik.Sitefinity.Feather**