DbNetSuiteCore comes as a [Nuget](https://www.nuget.org/packages/DbNetSuiteCore) package can be installed using the package manager
```pwsh
Install-Package DbNetSuiteCore
```
or by using the [dotnet CLI](https://learn.microsoft.com/en-us/dotnet/core/tools/)

```pwsh
dotnet add package DbNetSuiteCore
```
### Demo application
You can also install a demo web application with examples of DbNetSuiteCore components running against different data sources using the the [dotnet CLI](https://learn.microsoft.com/en-us/dotnet/core/tools/)

From the command line create a new folder and cd into it
```pwsh
mkdir dbnetsuitecore_app
cd dbnetsuitecore_app
```
Then install the DbNetSuiteCore demo application
```pwsh
dotnet new install DbNetSuiteCore.Templates
```
Create an instance of the demo application
```pwsh
dotnet new dbnetsuitecoresamples
```
You can then run the application
```pwsh
dotnet watch run
```