This wiki article will walk your through on how you can run your SignalR application in multiple machines with Redis as your backplane using Windows Azure Virtual Machines for scale out scenarios.

# NOTE: Scaleout is still in preview and is NOT recommended for production use

#Creating the Windows Azure Virtual Machines
First of all, we will spin up our virtual machines. What we want here is to have two **Windows Server 2008 R2** virtual machines for our SignalR application and we will name them as **Web1-08R2** and **Web2-08R2**. We will have the IIS installed on both of these servers and at the end, we will load balance the request on port 80.

Our third virtual machine will be another Windows Server 2008 R2 only for our Redis server. We will call this server **Redis-08R2**.

To spin up the VMs, go to [new Windows Azure Management Portal](https://manage.windowsazure.com/ "https://manage.windowsazure.com/") and hit New icon at the bottom-right corner.

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_1.PNG)

Creating a virtual machine running Windows Server 2008 R2 is explained [here](https://www.windowsazure.com/en-us/manage/windows/tutorials/virtual-machine-from-gallery/ "https://www.windowsazure.com/en-us/manage/windows/tutorials/virtual-machine-from-gallery/") in details. We followed the same steps to create our first VM named **Web1-08R2**.

The second VM we will be creating has a slightly different approach than the first one. Under the hood, every virtual machine is a cloud service instance and we want to put our second VM (Web2-08R2) under the same cloud service that our first web VM is running under. To do that, we need to follow the same steps as explained inside the previously mentioned article but when we come to 3rd step in the creation wizard, we should chose **Connect to existing Virtual Machine** option this time and we should choose our first VM we have just created.

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_9.PNG)

As the last step, we now need to create our redis VM which will be named Redis-08R2. We will follow the same steps as we did when we were creating our second web VM (Web2-08R2).

# Setting Up Redis as a Windows Service
To use Redis on a Windows machine, we went to [Redis on Windows prototype](https://github.com/MSOpenTech/redis "https://github.com/MSOpenTech/redis") GitHub page and cloned the repository and followed the steps explained under [How to build Redis using Visual Studio](https://github.com/MSOpenTech/redis#how-to-build-redis-using-visual-studio "https://github.com/MSOpenTech/redis#how-to-build-redis-using-visual-studio") section.

After you build the project, you will have all the files you need under *msvs\bin\release* path as zip files. **redisbin.zip** file will contain the redis server, redis command line interface and some other stuff. **rediswatcherbin.zip** file will contain the msi file to install redis as a windows service. You can just copy those zip files to your Redis VM and extract redisbin.zip under *c:\redis\bin*. Then follow the steps:

* Currently, [there is a bug in the RedisWatcher installer](https://github.com/MSOpenTech/redis/issues/1#issuecomment-6722716 "https://github.com/MSOpenTech/redis/issues/1#issuecomment-6722716") and if you don't have [Microsoft Visual C++ 2010 Redistributable Package](http://www.microsoft.com/en-us/download/details.aspx?id=5555 "http://www.microsoft.com/en-us/download/details.aspx?id=5555") installed on your machine, the service won't start. So, I installed it first.

* Copy this **[redis.conf](https://github.com/MSOpenTech/redis/blob/bksavecow/redis.conf "https://github.com/MSOpenTech/redis/blob/bksavecow/redis.conf")** file and put it under **c:\redis\bin** directory. Open it up and add a password by adding the following line of code:

	requirepass 1234567

    > Take this note into considiration when you are setting up your redis password:
    > 
    > *Warning: since Redis is pretty fast an outside user can try up to 150k passwords per second against a good box. This means that you should use a very strong password otherwise it will be very easy to break.*

* Then, extract the **rediswatcherbin.zip** somewhere and run the **InstallWatcher.msi** to install the service.

* Navigate to *C:\Program Files (x86)\RedisWatcher* directory. You will see a file named *watcher.conf* inside this directory. Open this file up and replace the entire file with the following text. Only difference here is that we are supplying the **redis.conf** file directory for the server to use:

		exepath c:\redis\bin
		exename redis-server.exe
		
		{
		 workingdir c:\redis\inst1
		 runmode hidden
		 saveout 1
		 cmdparms c:\redis\bin\redis.conf
		}
* Create a folder named **inst1** under *c:\redis* because we have specified this folder as working directory for our redis instance.

* When you do a search against windows services in PowerShell, you will see **RedisWatcherSvc** service is installed.

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_10_small.PNG)

* Run the following PowerShell command to start the service for the first time.

		(Get-Service -Name RedisWatcherSvc).Start()

Now we have a Redis server running on our VM. To test if it is actually running, open up a windows command window under c:\redis\bin and run the following command (assuming you set your password 1234567):

	redis-cli -h localhost -p 6379 -a 1234567

Now, you have a redis client running.

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_11.PNG)

Ping the redis to see if you are really authenticated:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_12.PNG)

Now, we are nearly set. As a last step in our redis server, we need to open up TCP port 6379 for external communication. You can do this under **Windows Firewall with Advanced Security** window as explained [here](http://www.2x.com/blog/2010/04/tech/configuring-the-windows-server-2008-r2-firewall-to-open-ports-for-2x-solutions/ "http://www.2x.com/blog/2010/04/tech/configuring-the-windows-server-2008-r2-firewall-to-open-ports-for-2x-solutions/").

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_14.PNG)

# Communicating Through Internal Endpoints Between Windows Azure Virtual Machines Under Same Cloud Service

When you are inside one of your web VMs, you can simply look up the redis VM by hostname.

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_15.PNG)

The hostname will resolve to DIP (Dynamic IP Address) which Windows Azure will use internally. We can configure public endpoints through Windows Azure Management Portal easily but in that case, we would be opening redis to the whole world. Also, if we communicate to our redis server through VIP (Virtual IP Address), we would always go through the load balancer which has its own additional cost.

So, we can easily connect to our redis server from any other connected VM by hostname.

# The SignalR Application with Redis
Our SignalR application will not be that much different from a normal SignalR application thanks to [SignalR.Redis](https://github.com/SignalR/SignalR.Redis "https://github.com/SignalR/SignalR.Redis") project. All you need to do is to add the [SignalR.Redis](http://nuget.com/packages/SignalR.Redis "http://nuget.com/packages/SignalR.Redis") nuget package into your application and configure SignalR to use Redis as the message bus inside the `Application_Start` method in *Global.asax.cs* file:

    protected void Application_Start(object sender, EventArgs e)
    {
        // Hook up redis
        string server = ConfigurationManager.AppSettings["redis.server"];
        string port = ConfigurationManager.AppSettings["redis.port"];
        string password = ConfigurationManager.AppSettings["redis.password"];

        GlobalHost.DependencyResolver.UseRedis(server, Int32.Parse(port), password, "SignalR.Redis.Sample");
    }

For our demo, the AppSettings should look like as below:

	<appSettings>
	    <add key="redis.server" value="Redis-08R2" />
	    <add key="redis.port" value="6379" />
	    <add key="redis.password" value="1234567" />
	</appSettings>

I put the application under IIS on our both web servers (Web1-08R2 and Web2-08R2) and configured them to run under .NET Framework 4.0 integrated application pool.

> For this demo, I am using the [Redis.Sample](https://github.com/SignalR/SignalR.Redis/tree/master/Redis.Sample "https://github.com/SignalR/SignalR.Redis/tree/master/Redis.Sample") chat application included inside the SignalR.Redis project.

Let's test them quickly before going public. I fired the both web applications inside the servers and here is the result:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_16_small.PNG)

Perfectly running! Let's open them up to the world.

# Opening up the Port 80 and Load Balancing the Requets
Our requirement here is to make our application reachable over HTTP and at the same time, we want to load balance the request between our two web servers.

To do that, we need to go to Windows Azure Management portal and set up the TCP endpoints for port 80.

First, we navigate to dashboard of our Web1-08R2 VM and hit Endpoints from the dashboard menu:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_17.PNG)

From there, hit the End Endpoint icon at the bottom of the page:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_18.PNG)

A wizard is going to appear on the screen:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_19.PNG)

Click the right-arrow icon and go to next step which is the last one and we will enter the port details there:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_20.PNG)

After that, our endpoint will be created:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_21.PNG)

Follow the same steps of Web2-08R2 VM as well and open the *Add Endpoint* wizard. This time, we will be able to select Load-balance traffic on an existing port. Chose the previously created port and continue:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_22.PNG)

At the last step, enter the proper details and hit save:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_23.PNG)

We will see our new endpoint is being crated but this time **Load Balanced** column indicates **Yes**.

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_24.PNG)

As we configured our web applications without a host name and they are exposed through port 80, we can directly run reach our application through the URL or Public Virtual IP Address (VIP) which is provided to us. When we run our application, we should see it running as below:

![image](http://tugberk.blob.core.windows.net/tugberkugurlu-blog/SingalR-with-Redis-Running-on-a-Windows-Azure-Virtual-Machine_25_small.PNG)

No matter which server it goes, the message will be broadcasted to every client because we will be using Redis as a message bus.

# References

* [SignalR.Redis on Github](https://github.com/SignalR/SignalR.Redis "https://github.com/SignalR/SignalR.Redis")
* [Redis on Windows prototype](https://github.com/MSOpenTech/redis "https://github.com/MSOpenTech/redis")
* [How to Create a Custom Virtual Machine](https://www.windowsazure.com/en-us/manage/windows/how-to-guides/custom-create-a-vm/ "https://www.windowsazure.com/en-us/manage/windows/how-to-guides/custom-create-a-vm/")
* [How to Set Up Communication with a Virtual Machine](https://www.windowsazure.com/en-us/manage/windows/how-to-guides/setup-endpoints/ "https://www.windowsazure.com/en-us/manage/windows/how-to-guides/setup-endpoints/")