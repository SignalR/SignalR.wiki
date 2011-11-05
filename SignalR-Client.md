The SignalR client works with WP7 applications as well as .net applications.

# Setup
To use SignalR with a .NET application, install [SignalR.Client](http://nuget.org/List/Packages/SignalR.Client):

    Install-Package SignalR.Client

To use SignalR with a Windows Phone application, install [SignalR.Client.WP7](http://nuget.org/List/Packages/SignalR.Client.WP7):

    Install-Package SignalR.Client.WP7

After doing this, you should be able to connect to SignalR endpoints.

This documentation explains how to interact with a PersistentConnection, to see the documentation on interacting with Hubs see (Hubs).

## Connection API
To connect to a PersistentConnection endpoint, create a connection with the appropriate URL:

    var connection = new Connection("http://mysite/echo");

### Task Connection.Start()
Starts the connection.

* Returns a task that represents when negotiation is complete.

**Example**

    connection.Start().ContinueWith(task => 
    {
        if(task.IsFaulted) 
        {
            Console.Writeline("Failed to start: {0}", task.Exception.GetBaseException());
        }
        else 
        {
            Console.WriteLine("Success! Connected with client id {0}", connection.ClientId);
            // Do more stuff here
        }
    });

### Task Connection.Send(string data)
Sends data over the connection.

* Returns a task that represents when the send operation is complete.

**Example**

    connection.Send("Hello").ContinueWith(task =>
    {
        if(task.IsFaulted)
        {
            Console.WriteLine("Send failed {0}", task.Exception.GetBaseException());
        }
        else
        {
            Console.WriteLine("Success");
        }
    };

### void Connection.Stop
Stops the current connection. 

* Raises the connection.Closed event. 
* Sets IsActive to false.

**Example**

    connection.Stop();

### Connection.Received (event Action\<string\>)
Triggered when data is received from the connection.

* The string will be in JSON format.

**Example**

    connection.Received += data => 
    {
        Console.WriteLine(data);
    };

### Connection.Error (event Action\<Exception\>)
Triggered when there is an error. Note that the connection is still active even after errors occur. To stop the connection, use conncection.Stop().

    connection.Error += ex =>
    {
        Console.WriteLine("An error occurred {0}", ex.Message);
    };

### Connection.Closed (event Action)
Triggered when the connection is closed. Calling stop will trigger this event.

    connection.Closed += () =>
    {
        Console.WriteLine("Connection with client id {0} closed", connection.ClientId);
    };

### bool Connection.IsActive
* Gets a boolean value indicating if connection is still active.

### string Connection.ClientId
* Gets or sets the client Id for the current connection.

### long? Connection.MessageId
* Gets or sets the message id for the current connection.

### IEnumerable\<string\> Groups
* Gets the groups that this connection are associated with.

## Code Sample

    var connection = new Connection("http://localhost/echo");
    connection.Received += data => 
    {
        Console.WriteLine(data);
    };

    connection.Start().ContinueWith(task => 
    {
        connection.Send("From C#");
    });

## Using Rx with SignalR.Client connections
We also have an IObserable implementable for the connection object. To use it just call the **AsObservable** extension method.

* Note, to use the Rx Linq extension methods you need to install the NuGet package for [Reactive Extensions](http://nuget.org/List/Packages/Rx-Main)

**Example**

    IObservble<string> observable = connection.AsObservable();
    observable.Subscribe(data => Console.WriteLine(data));
