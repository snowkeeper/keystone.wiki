## Add SockJS to your app
### From your keystone start file
```javascript
var keystone = require('keystone');
var sockjs  = require('sockjs');
var sharedsession = require("express-socket.io-session");

var io = sockjs.createServer();

io.on('connection', function (conn) {
	conn.write("Hello WebSocket!");
});

keystone.init(...)

keystone.start({
    onHttpServerCreated: function() {
        io.installHandlers(keystone.httpServer, {prefix:'/messaging'});
    },
});
```