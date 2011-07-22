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

* **callback()** A callback function to invoke when the connection has been successfully established.**

*Example*

    var connection = signalR("foo.ashx");
    connection.start(function() {
        alert("connection started!");
    });

