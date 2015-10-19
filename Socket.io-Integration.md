[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Socket.io**
## Integrate socket.io
### Create a module to export your socket setup.
socket.io.js
```javascript
var debug = require('debug')('keystone:io')
var keystone = require('keystone');
var sock = require('socket.io')();
var sharedsession = require("express-socket.io-session");

module.exports = function(callback) {
	sock.serveClient(false);
	
	var io = this.io = sock.attach(keystone.httpServer);
	
	/* set up session middleware */
	io.use(sharedsession(keystone.get('express session'), keystone.get('session options').cookieParser));
	
	/* create namespace */
	var listNamespace = io.of('/lists');
	
	/* session management */
	listNamespace.use(sharedsession(keystone.get('express session'), keystone.get('session options').cookieParser));
	
	/* auth middleware */
	/** 
	 * check for custom auth function
	 * opts.auth = function(socket, next) { next();}
	 * should add user credentials to socket.handshake.session.user
	 * must call next to proceed
	 * call next with argument to error out
	 * */
	if(_.isFunction(opts.auth)) {
		// user function
		var authFunction = opts.auth;
	
	} else {
		// check for a session and see if the user can
		var authFunction = function(socket, next) {
			if (socket.handshake.session) {
				debug('live socket session', socket.handshake.session)
				var session = socket.handshake.session;
				if(!session.userId) {
					debug('request without userId session');
					return next(new Error('Authentication error'));
				} else {
					var User = keystone.list(keystone.get('user model'));
					User.model.findById(session.userId).exec(function(err, user) {

						if (err) {
							return next(new Error(err));
						}
						if(!user.isAdmin) {
							return next(new Error('User is not authorized'))
						}
						session.user = user;
						next();

					});
				
				}
			} else {
				debug('session error');
				next(new Error('Authentication session error'));
			}
		
		} // end auth function
	} // end auth seletion
	
	/* add auth middleware */
	listNamespace.use(function(socket, next){
		if(!keystone.get('auth')) {
			next();
		} else {
			authFunction(socket, next);
		}
	});
	
	/* list events */
	listNamespace.on("connection", function(socket) {
		// mock the express req object with user.
		var req = {
			user: socket.handshake.session.user
		}
		socket.on("disconnect", function(s) {
			
		});
		socket.on("join", function(room) {
			socket.join(room.room);
		});
		socket.on("leave", function(room) {
			socket.leave(room.room);
		}); 
	});
	
        callback(io);
}
```
### Incorporate into your app
In your main keystone setup file add:
```javascript
var sock = require('./socket.io.js');
var keystone = require('keystone');

keystone.init(...)
keystone.start({
    /* onStart: works as well */
    onHttpServerCreated: function() {
        socks(function(io) {
            var socket = keystone.set('io',io)
            .set('socket', io.of('/lists'))
            .get('socket');
            socket.emit('ready');
        }
    },
});

```