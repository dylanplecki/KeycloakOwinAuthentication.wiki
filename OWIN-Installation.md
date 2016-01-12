The OWIN project can be installed via the official NuGet package `Owin.Security.Keycloak` by the integrated NuGet package manager or at the NuGet Gallery [project website](https://www.nuget.org/packages/Owin.Security.Keycloak). After installing this package and the required & recommended packages listed below, please refer to the [[Usage|OWIN-Usage]] and [[Configuration|OWIN-Configuration]] wiki pages.

If you wish to use this for a native C# application, or just want a basic .NET library for interacting with the Keycloak server, take a look at the `KeycloakIdentityModel` NuGet package below and refer to the Native Application wiki pages.

## NuGet Packages

For ASP.NET and OWIN functionality:
- `Owin.Security.Keycloak` ([link](https://www.nuget.org/packages/Owin.Security.Keycloak))

For native applications or basic functionality:
- `KeycloakIdentityModel` ([link](https://www.nuget.org/packages/KeycloakIdentityModel))

Required NuGet package(s) for hosting on ASP.NET / IIS:
- `Microsoft.Owin.Host.SystemWeb` ([link](https://www.nuget.org/packages/Microsoft.Owin.Host.SystemWeb))

Recommended NuGet package(s) for hosting on ASP.NET / IIS:
- `Microsoft.Owin.Security.Cookies` ([link](https://www.nuget.org/packages/Microsoft.Owin.Security.Cookies))