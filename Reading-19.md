# Socket.io Namespaces and Rooms

## Namespaces
* Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.
### Default namespace
* We call the default namespace / and it’s the one Socket.IO clients connect to by default, and the one the server listens to by default.
### Custom namespaces
* To set up a custom namespace, you can call the of function on the server-side:
* const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');

***

##  Rooms
* Within each namespace, you can also define arbitrary channels that sockets can join and leave.
### Joining and leaving
* You can call join to subscribe the socket to a given channel:

io.on('connection', function(socket){
  socket.join('some room');
});
* And then simply use to or in (they are the same) when broadcasting or emitting:

io.to('some room').emit('some event');
* To leave a channel you call leave in the same fashion as join.
### Default room
* Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id.
io.on('connection', function(socket){
  socket.on('say to someone', function(id, msg){
    socket.broadcast.to(id).emit('my message', msg);
  });
});

### Disconnection
* Upon disconnection, sockets leave all the channels they were part of automatically, and no special teardown is needed on your part.