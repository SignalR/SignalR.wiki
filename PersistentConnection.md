# Persistent Connections
A PersistentConnection is an IHttpHandler that has an api for exposing a SignalR service over http.

To create a new endpoint. Create a new class that derives from **PersistentConnection**.

    public class MyEndPoint : PersistentConnection 
    {
    }

To make this endpoint accessible, add a route to Application_Start (or something similar):

    using SignalR.Routing;

    public void Application_Start() {
        RouteTable.Routes.MapConnecton<MyEndPoint>("echo", "echo/{*operation}");
    }

This will expose make /echo a SignalR endpoint.

## PersistentConnection API

### Task PersistentConnection.OnConnectedAsync(HttpContextBase context, string clientId)
Called when a new connection is made.

* **context** - The HttpContext associated with this connection.
* **clientId** - The client id of the new connection.
* **NOTE: You can use OnConnected if you just want to do synchronous work and not have to return a Task.**

**Example**

    public class MyEndPoint : PersistentConnection 
    {
        protected override Task OnConnectedAsync(HttpContextBase context, string clientId)
        {
            Connection.Broadcast("Client " + clientId + " connected");
        }
    }

### Task PersistentConnection.OnReceivedAsync(string clientId, string data)
Called when data is received from on the connection.

* **clientId** - The id of the client that sent the data
* **data** - The payload received from the client
* **NOTE: You can use OnReceived if you just want to do synchronous work and not have to return a Task.**

**Example**

    public class MyEndPoint : PersistentConnection 
    {
        protected override Task OnReceivedAsync(string clientId, string data) 
        {
            Connection.Broadcast("Client " + clientId + " sent " + data);   
        }
    }

### Task PersistentConnection.OnDisconnectAsync(string clientId)
Called when data is received from on the connection.

* **clientId** - The id of the client that disconnected
* **NOTE: You can use OnDisconnect if you just want to do synchronous work and not have to return a Task.**

**Example**

    public class MyEndPoint : PersistentConnection 
    {
        protected override Task OnDisconnectAsync(string clientId) 
        {
            Connection.Broadcast("Client " + clientId + " disconncted");   
        }
    }


### IConnection PersistentConnection.Connection
* Gets the IConnection for this PersistentConnection.

