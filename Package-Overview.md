# Package Overview
### SignalR is on [NuGet](http://www.nuget.org)
SignalR is broken up into a few packages:

### Samples

* [Microsoft.AspNet.SignalR.Sample](http://nuget.org/List/Packages/SignalR.Sample) - A sample stock ticker you can quickly and easily bring into your app to get a working sample up and running. 

### Meta package

* [Microsoft.AspNet.SignalR](http://nuget.org/List/Packages/Microsoft.AspNet.SignalR) - A meta package that brings in everything you need to run it on IIS and ASP.NET (you should install this).

### Core

* [Microsoft.AspNet.SignalR.Core](http://nuget.org/List/Packages/Microsoft.AspNet.SignalR.Core) - Server side components needed to build SignalR endpoints

### Hosts

* [Microsoft.AspNet.SignalR.Hosting.AspNet](http://nuget.org/List/Packages/Microsoft.AspNet.SignalR.Hosting.AspNet) - AspNet host for SignalR

### Clients

* [Microsoft.AspNet.SignalR.Js](http://nuget.org/List/Packages/SignalR.Js) - Javascript client for SignalR

* [Microsoft.AspNet.SignalR.Client](http://nuget.org/List/Packages/Microsoft.AspNet.SignalR.Client) - .NET client for SignalR (includes WinRT client)

#### These packages are deprecated and new ones are coming to replace them
* [SignalR.Client.WP7](http://nuget.org/List/Packages/SignalR.Client.WP7) - Windows Phone client for SignalR

* [SignalR.Client.Silverlight](http://nuget.org/List/Packages/SignalR.Client.Silverlight) - Silverlight 4 client for SignalR

* [SignalR.Client.Silverlight5](http://nuget.org/List/Packages/SignalR.Client.Silverlight5) - Silverlight 5 client for SignalR

### Dependency Resolvers

These need to be recompiled, we won't be shipping these.

* Ninject dependeny resolver for SignalR - https://github.com/SignalR/SignalR.Ninject

### Scaleout Buses

* [Microsoft.AspNet.SignalR.Redis](http://nuget.org/List/Packages/Microsoft.AspNet.SignalR.Redis) - Redis scaleout for SignalR

* [Microsoft.AspNet.SignalR.ServiceBus](http://nuget.org/List/Packages/Microsoft.AspNet.SignalR.ServiceBus) - Service bus scaleout for SignalR