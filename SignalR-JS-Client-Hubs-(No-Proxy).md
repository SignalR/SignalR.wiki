# SignalR JavaScript Client (Hubs)
The SignalR javascript client comes in the form of a jQuery plugin.

## Setup

Include the following scripts on your page:
```html
<script src="Scripts/jquery-1.6.4.min.js" type="text/javascript"></script>
<script src="Scripts/jquery.signalR.min.js" type="text/javascript"></script>
```

## Programming Model

### $.hubConnection( url )
Creates a new connection. The url is optional. By default it points to /signalr.

* Returns a hubConnection.

**Example**
```javascript
var connection = $.hubConnection();
```

The hubConnection is a derived class of [$.connection](https://github.com/SignalR/SignalR/wiki/SignalR-JS-Client) with a few new methods specific to hubs.

### connection.createHubProxy( hubName )
* **hubName** - The name of the hub to create a proxy for.

* Returns a hub proxy.

**Example**
```javascript
var proxy = connection.createHubProxy('chat');
```

## The hub proxy

### hubProxy.invoke( method, args )
* **method** - The name of the method to invoke
* **args** - The arguments to the method.

**Example 1**
```javascript
var proxy = connection.createHubProxy('chat'),
    msg = 'hello';
proxy.invoke('send', msg);
```

**Example 2 (Multiple parameters)**
```javascript
var proxy = connection.createHubProxy('chat'),
    msg = 'hello',
    room = 'main';
    
proxy.invoke('send', msg, room);
```

**Example 3 (Return value)**
```javascript
proxy.invoke('add', 1, 2)
     .done(function(result) {
         console.log('The result is ' + result);
     });
```

### hubProxy.on( eventName, handler(args...) )
* **eventName** - The name of the event to subscribe to
* **handler(args...)** - The callback to the event name

**Example**
```javascript
var proxy = connection.createHubProxy('chat');
proxy.on('addMessage', function(msg) {
    console.log(msg);
});
```


## Cross Domain Support
You can talk to SignalR servers via the jsonp transport or by using cors (not supported by all browsers).

Cross domain urls are auto detected. We'll use xhr by default if the client (your browser) supports it. Otherwise it'll fall back to jsonp longpolling.

```javascript
var connection = $.hubConnection('http://localhost:8081/');

connection.start();
```

To use jsonp longpolling, you can specify that option explicitly:


```javascript
var connection = $.hubConnection('http://localhost:8081/');

connection.start({ jsonp: true });
```