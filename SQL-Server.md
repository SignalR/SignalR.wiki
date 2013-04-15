This article explains how to use the SQL Server backplane for SignalR.

### Scaleout is in beta and is NOT recommended for production use

### SQL Server Setup

You'll need to create a database if you don't already have one. SignalR will auto-create the required tables but not the database itself.

SignalR will use [SQL Server Query Notifications](http://msdn.microsoft.com/en-us/library/ms130764.aspx) if Service Broker is enabled in your database, which can result in less calls to your SQL Server and less latency when sending messages at a slower rate (e.g. > 10 secs between each message). You can enable Service Broker by executing the following TSQL command against your database:

```sql
ALTER DATABASE YourDatabaseName SET ENABLE_BROKER
```

### Supported Versions and Editions
SignalR supports SQL Server 2005 and above in all desktop and server editions.

*It does not support SQL Server Compact Edition or SQL Azure.*

### Setting up NuGet References

Install the SignalR libraries using NuGet:

`Install-Package Microsoft.AspNet.SignalR -pre`

Install the Microsoft.AspNet.SignalR.SqlServer package using NuGet:

`Install-Package Microsoft.AspNet.SignalR.SqlServer -pre`

## Wiring Up the SQL Server Provider
To wire up the SQL Server implementation, you'll need to add a little code to your App_Start or Global.asax.cs file. The use of a single extension method allows for the wire-up process, the signature of which is displayed below. 

### Sample Global.asax.cs Usage
The code below demonstrates how to wire up SQL Server from within a C# Global.asax file using a connection string set in your application's web.config file.

```csharp
using System;
using System.Web.Routing;
using Microsoft.AspNet.SignalR;

namespace SqlServerBackedSignalR
{
    public class Global : System.Web.HttpApplication
    {
        protected void Application_Start(object sender, EventArgs e)
        {
            string connectionString = System.Configuration.ConfigurationManager.ConnectionStrings["YourConnectionStringName"].ConnectionString;
            
            GlobalHost.DependencyResolver.UseSqlServer(connectionString);
            
            RouteTable.Routes.MapHaps();
        }
   }
}
```