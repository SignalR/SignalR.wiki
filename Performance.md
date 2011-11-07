# Performance

ASP.NET and IIS scale very well, but you'll need to change a few settings to set up your server for lots of concurrent connections, as opposed to lots of requests per second.

## IIS Configuration

### Max concurrent requests per application
Increase the number of concurrent requests IIS will serve at once:

* Open %windir%\inetsrv\config\applicationHost.config
* Locate the serverRuntime element
* Add the appConcurrentRequestLimit attribute if not already there and set it to a suitable number (5000 is the default in IIS7+)

**Example**

    <serverRuntime appConcurrentRequestLimit="250000" />

## ASP.NET Configuration

### Maximum Concurrent Requests Per CPU 
By default ASP.NET 4.0 sets the maximum concurrent connections to 5000 per CPU. If you need more concurrent connections then you need to increase the maxConcurrentRequestsPerCPU setting. This is the a

* Open %windir%\Microsoft.NET\Framework\v4.0.30319\aspnet.config (**Framework64 for 64bit processes**)

**Example**


### Request Queue Limit
When the total amount of connections exceed the maxConcurrentRequestsPerCPU setting (i.e. maxConcurrentRequestsPerCPU * number of logical processors), ASP.NET will start throttling requests using a queue.

* Open %windir%\Microsoft.NET\Framework\v4.0.30319\Config\machine.config (Framework64 for 64bit processes)
* Locate the processModel element
* Set the autoConfig attribute to false and the requestQueueLimit attribute to a suitable number

**Example**

    <processModel autoConfig="false" requestQueueLimit="250000" />

### Other Resources
* [aspnet.config](http://msdn.microsoft.com/en-us/library/dd560842.aspx)
* [ASP.NET Thread Usage on IIS 7.5, IIS 7.0, and IIS 6.0](http://blogs.msdn.com/b/tmarq/archive/2007/07/21/asp-net-thread-usage-on-iis-7-0-and-6-0.aspx)