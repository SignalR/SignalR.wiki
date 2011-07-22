# start()

Starts the connection so that it can be used to send and received messages. A connection cannot send or receive messages until the start method has been called and the connection successfully established.

* [start()](#start)
* [start( callback )](#start_callback)
* [start( settings )](#start_settings)
* [start( settings, callback )](#start_settings_callback)

---

[start_callback]
## .start()    _Returns: [signalR]_

**Description**
Starts the connection using the default settings.

**Example**

{code:javascript}
var connection = signalR("foo.ashx");
connection.start();
{code:javascript}
