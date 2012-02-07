# Extensiblity
SignalR is built with dependency injection in mind. You can replace most of SignalR pieces with your own implementations and even replace the `IDependencyResolver` with one of your own. If you're familiar with DI in ASP.NET MVC, then it should feel similar.

## Replacing individual components
You can replace individual parts of SignalR without replacing the `DependencyResolver` by calling `DependencyResolver.Register(type, Func<object>)`:

    DependencyResolver.Register(typeof(IClientIdFactory), () => new CustomIdFactory());

## Replaceable components
The following lists the pluggable interfaces in SignalR.

* `IMessageStore` - Stores messages that are broadcast.
* `ISignalBus` - Pub sub backing store.
* `IClientIdFactory` - Generates client ids.
* `IJsonStringifier` - Serializes objects into JSON.
* `IPersistentConnectionFactory` - Creates persistent connection instances.
* `IHubLocator` - Locates all available hubs.
* `IHubTypeResolver` - Resolves hub type from a hub name.
* `IHubActivator` - Creates hub instances from a type. 
* `IHubFactory` - Creates hub instances from a hub name.
* `IJavaScriptProxyGenerator` - Generates the client proxy for hubs.


## Replacing the DependencyResolver (ASP.NET)
You can change the `DependencyResolver` to use your DI container of choice by calling `AspNetHost.SetResolver`. There are already some implementations in the community:

* [SignalR.Ninject](http://nuget.org/List/Packages/SignalR.Ninject)