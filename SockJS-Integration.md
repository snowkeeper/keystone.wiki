[**Learn**](Home) > [**Code Examples**](Code-Examples) > **SockJS**
## Integrate SockJS
### Create a module to export your socket setup.
sockjs.js
```javascript
var debug = require('debug')('keystone:io')
var sockjs  = require('sockjs');
var sharedsession = require("express-socket.io-session");

module.exports = function(keystone, callback) {
    var sockjs_opts = {sockjs_url: "http://cdn.sockjs.org/sockjs-0.3.min.js"};
    var io = sockjs.createServer(sockjs_opts);

    io.on('connection', function (conn) {
        conn.write("Hello WebSocket!");
    });
    
    io.installHandlers(keystone.httpServer, {prefix:'/messaging'});

    callback(io);
}
```
### Incorporate into your app
In your main keystone setup file add:
```javascript
var socks = require('./sockjs.js');
var keystone = require('keystone');

keystone.init(...)
keystone.start({
    /* onStart: works as well */
    onHttpServerCreated: function() {
        socks(keystone, function(io) {
            var socket = keystone.set('io',io)
            .get('io');
            socket.emit('ready');
        }
    },
});

```