This article explains how to use the Windows Azure Service Bus backplane for SignalR.

### Scaleout is in beta and is NOT recommended for production use

### Service Bus Setup

You'll need to create a service Bus namespace using the Windows Azure management portal:

http://msdn.microsoft.com/en-us/library/windowsazure/hh690931.aspx

SignalR sends messages between web server nodes using Service Bus Topics. Pricing details for Topics can be found at http://www.windowsazure.com/en-us/pricing/details/service-bus/

### Setting up NuGet References

Install the SignalR libraries using NuGet:

`Install-Package Microsoft.AspNet.SignalR -pre`

Install the Microsoft.AspNet.SignalR.ServiceBus package using NuGet:

`Install-Package Microsoft.AspNet.SignalR.ServiceBus -pre`

## Wiring Up the Windows Azure Service Bus Provider
To wire up the service bus implementation, you'll need to add a little code to your App_Start or Global.asax.cs file. The use of a single extension method allows for the wire-up process, the signature of which is displayed below. 

### Sample Global.asax.cs Usage
The code below demonstrates how to wire up the Service Bus from within a C# Global.asax file. The values copied from the Windows Azure Service Bus administration dialogs has been pasted into the C# file.

```csharp
using System;
using System.Web.Routing;
using Microsoft.AspNet.SignalR;

namespace WindowsAzureServiceBusBackedSignalR
{
    public class Global : System.Web.HttpApplication
    {
        protected void Application_Start(object sender, EventArgs e)
        {
            string connectionString = "";
             
            GlobalHost.DependencyResolver.UseServiceBus(connectionString, "MyApplicationName");  

            RouteTable.Routes.MapHubs();
        }
   }
}
```