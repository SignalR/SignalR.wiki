# Using SignalR Selfhost (deprecated)
The default SelfHost implementation is built on HttpListener and can be hosted in any kind of application (Console, Windows Service etc). 

## Getting Started

### SignalR 2.x

To get started, Install the following packages:

```
Install-Package Microsoft.AspNet.SignalR.SelfHost -pre
```

```csharp
using System;
using Microsoft.AspNet.SignalR;
using Microsoft.Owin.Hosting;
using Owin;

namespace SignalR.Hosting.Self.Samples
{
    class Program
    {
        static void Main(string[] args)
        {
            // This will *ONLY* bind to localhost, if you want to bind to all addresses
            // use http://*:8080 to bind to all addresses. 
            // See http://msdn.microsoft.com/en-us/library/system.net.httplistener.aspx for more info
            string url = "http://localhost:8080";

            using (WebApp.Start<Startup>(url))
            {
                Console.WriteLine("Server running on {0}", url);
                Console.ReadLine();
            }
        }
    }
    
    class Startup
    {
        public void Configuration(IAppBuilder app)
        {     
            // Turn cross domain on 
            var config = new HubConfiguration { EnableCrossDomain = true };

            // This will map out to http://localhost:8080/signalr by default
            app.MapHubs(config);
        }
    }
        
    public class MyHub : Hub
    {
        public void Send(string message)
        {
            Clients.All.addMessage(message);
        }
    }
}
```


### SignalR 1.1.x

To get started, Install the following packages:

```
Install-Package Microsoft.Owin.Hosting -pre
Install-Package Microsoft.Owin.Host.HttpListener -pre
Install-Package Microsoft.AspNet.SignalR.Owin
```

```csharp
using System;
using Microsoft.AspNet.SignalR;
using Microsoft.Owin.Hosting;
using Owin;

namespace SignalR.Hosting.Self.Samples
{
    class Program
    {
        static void Main(string[] args)
        {
            // This will *ONLY* bind to localhost, if you want to bind to all addresses
            // use http://*:8080 to bind to all addresses. 
            // See http://msdn.microsoft.com/en-us/library/system.net.httplistener.aspx for more info
            string url = "http://localhost:8080";

            using (WebApplication.Start<Startup>(url))
            {
                Console.WriteLine("Server running on {0}", url);
                Console.ReadLine();
            }
        }
    }
    
    class Startup
    {
        public void Configuration(IAppBuilder app)
        {     
            // Turn cross domain on 
            var config = new HubConfiguration { EnableCrossDomain = true };

            // This will map out to http://localhost:8080/signalr by default
            app.MapHubs(config);
        }
    }
        
    public class MyHub : Hub
    {
        public void Send(string message)
        {
            Clients.All.addMessage(message);
        }
    }
}
```

## Javascript client
The JS SignalR Hubs script supports cross-domain requests, allowing a self-hosted server to be consumed from a JS client by setting the `url` property on the connection before calling `start()`. For more information, please see the section on Cross Domain Support in [SignalR JS Client Hubs](http://github.com/SignalR/SignalR/wiki/SignalR-JS-Client-Hubs).