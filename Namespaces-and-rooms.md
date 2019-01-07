## Websockets: Namespaces and rooms

The `npm` package `socket.io` comes with the ability for different users to join namespaces and rooms, and for events to be sent to all the sockets in a given namespace and/or room.

This is super handy for controlling who receives a notification when an event happens!

### Namespaces

A namespace is much like a route on a web server. When you go to index.html/`home` or index.html/`about`, those are routes. Nanespaces are different but are designated in a similar way:

To create a namespace in JavaScript using the node package `socket.io`, the command is:
```JavaScript
const myCustomNamespace = io.of('/my-namespace')
```

Where `io` is the server socket. The namespace can then be referenced: 
```JavaScript
myCustomNamespace.on('connection', (socket) => {
  console.log('someone connected');
});
```
Here we are adding an event listener to the namespace, looking for the `.connection` event.

### Rooms

Each namespace can have multiple rooms that users can join and leave.

To put a socket into a room, run the command:
```JavaScript
socket.join('myCustomRoom');
```
This can be as part of a connection event if there is a default room, or as part of some server logic based on some other event. Perhaps when a user emits a 'join' event, the server can put their socket into a room!

To send events to a particular room within a namespace, run the command:

```JavaScript
io.to('myCustomRoom').emit('an event');
```
Where `io` is our server socket, `'an event'` is the name of the event that we're emitting, and `'myCustomRoom'` is a string with the same name as our room.

There's a lot more to this, and actually using it takes a little work and some real understanding. Take a look at the docs [here](https://socket.io/docs/rooms-and-namespaces/) to get a better understanding!

