# start()

Starts the connection so that it can be used to send and received messages. A connection cannot send or receive messages until the start method has been called and the connection successfully established.

* [start()](#start)
* [start( callback )](#start_callback)
* [start( settings )](#start_settings)
* [start( settings, callback )](#start_settings_callback)

## .start()    _Returns: [[signalR|Reference-JS-signalR]]_

**Description**
Starts the connection using the default settings.

**Example**

    var connection = signalR("foo.ashx");
    connection.start();

## .start( callback )    _Returns: [[signalR|Reference-JS-signalR]]_

**Description**
Starts the connection using the default settings and executes the passed callback once the connection has been established.

**Parameters**

- **callback()** A callback function to invoke when the connection has been successfully established.**

*Example*

    var connection = signalR("foo.ashx");
    connection.start(function() {
        alert("connection started!");
    });

## .start( settings )    _Returns: [[signalR|Reference-JS-signalR]]_

**Description**
Starts the connection using the passed settings.

**Parameters**

- **settings** A set of key value pairs that configure the connection. All settings are optional.
- **transport** Details of the transport to use. Can be a kwown transport name (that maps to a member on signalR.transports), a transport object, or an array of each. If an array, each transport will be tried until one succeeds or all fail. Defaults to "auto", which will try all transports on signalR.transports until one succeeds or all fail.
- **callback()** A callback function to invoke when the connection has been successfully established. Defaults to undefined (no callback).

**Example**

<pre>
    var connection = signalR("foo.ashx");
    connection.start({ transport: "longPolling" }); // only try longPolling, by name  
</pre>
<pre>
    var connection = signalR("foo.ashx");
    connection.start({ transport: signalR.transports.webSockets }); // only try webSockets, by object  
</pre>
<pre>
    var myCustomTransport = makeTransport();
    var connection = signalR("foo.ashx");
    connection.start({ transport: myCustomTransport }); // only try my custom transport object  
</pre>
<pre>
    var connection = signalR("foo.ashx");
    connection.start({ transport: ["longPolling","webSockets"] }); // try longPolling then webSockets  
</pre>

## .start( settings, callback )    _Returns: [[signalR|Reference-JS-signalR]]_

**Description**
Starts the connection using the passed settings, and executes the passed callback once the connection has been established.

**Parameters**

- *settings* A set of key value pairs that configure the connection. All settings are optional.
    - *transport* Details of the transport to use. Can be a known transport name, a transport object, or an array of each. If an array, each transport will be tried until one succeeds or all fail. Defaults to "auto", which will try all transports on signalR.transports until one succeeds or all fail.
    - *callback()* A callback function to invoke when the connection has been successfully established.
- *callback()* A callback function to invoke when the connection has been successfully established.

**Example**

<pre>
    var connection = signalR("foo.ashx");
    connection.start({ transport: "longPolling" }, function() {
    alert("connection started!");
});
</pre>