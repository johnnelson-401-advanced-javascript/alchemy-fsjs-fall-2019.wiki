# Socket.IO

### What are web sockets?  
Web Sockets allow a Full-Duplex communication along a TCP connection. This allows a connection to both send and receive at the same time. Much like a Walkie-Talkie vs a Telephone connection; 
* Simplex - On a Walkie-Talkie or Simplex communication, the device can only listen, or talk, but not both at the same time. So if someone wants to talk to you while you're talking you won't receive their broadcast. Communications are only one direction at a time.
* Duplex - Over a duplex channel, like a telephone, communications can go back and forth simultaneously. This is a bigger deal with TCP connections because it allows the server to push changes directly to a client with an open connection. Otherwise the client has to request data from the server. A dated example would be comparing modern Chatrooms to IRC (internet relay chat). A modern chat you get an updated chatroom immediately as a reply is posted, without having to manually request the most updated version from the server.

## Setting up Socket.IO
Socket.io is a common Node package that allows use to easily set up a socket connection between our backend and our front end. It runs on an Express server and can be installed easily by running   
`npm install express socket.io` in a terminal window on an open project. 
You will have to initialize your server like normal,
``` 
var app = require('express')();
var http = require('http').Server(app);

app.get('/', function(req, res) {
   res.sendfile('index.html');
});

http.listen(3000, function() {
   console.log('listening on *:3000');
});
```

After installing socket.io we will then set up a route for the web socket connection. 
```
//Whenever someone connects this gets executed
io.on('connection', function(socket) {
   console.log('A user connected');

   //Whenever someone disconnects this piece of code executed
   socket.on('disconnect', function () {
      console.log('A user disconnected');
   });
});
```
### The frontend and backend, together
``` 
io.on('connection', function(socket) {
   console.log('A user connected');

   //Send a message when 
   setTimeout(function() {
      //Sending an object when emmiting an event
      socket.emit('testerEvent', { description: 'A custom event named testerEvent!'});
   }, 4000);

   socket.on('disconnect', function () {
      console.log('A user disconnected');
   });
});
```
This would set up our server to `emit` a testerEvent. Then we need to set up the front end application to respond accordingly.

```
   <script>
      var socket = io();
      socket.on('testerEvent', function(data){document.write(data.description)});
   </script>
```
This would allow our front end to `write` whatever our testerEvent emits to our front end webpage. Now if we want our app to `emit` an event as well, we can!
```
      var socket = io();
      socket.emit('clientEvent', 'Sent an event from the client!');
   </script>
```

That essentially is the meat and potatoes of setting up socket.io.
* Initialize your npm with socket.io and express.
* Establish your routes and paths for appropriate sockets to open
* Create emitters and listeners for `events` that you want to have your application respond to.
* Have Fun, it's a simple piece of tech that allows a LOT of potential for REAL-TIME interactions (minus lag of course)