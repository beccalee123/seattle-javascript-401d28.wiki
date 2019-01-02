## Lightning talks & Whiteboarding
- We'll record ourselves. Can just use QuickTime.
- Geeks for Geeks is a good resource for practicing data structures & algorithms, etc.: https://www.geeksforgeeks.org/
- Visualgo is also great for practicing: https://visualgo.net/en
- Lots of linked list problems are solved with either switching arrow direction, or using tortoise and hare functionality to traverse through the list.

## Code Review
- **TODO: ADD VIDEO LINKS**
- Good to approach by updating everything to events and THEN modularize
- Emits will emit to ALL the files
- Emits can be inside of functions. Think of them as a function call
- Weekend project will have a big emphasis on EDD
- Be careful about the order in which you declare functions when using arrow functions. If you declare it after using it, it won't be available and thus won't work.
- The require-directory part of the lab requires an npm install to work. It lets you require in an entire folder, rather than needing to require in each individual file
- Code will be posted. Keep it handy for a reference
- With the new plugin we use, it provides the params, but we should go in and give some further description

## Socket.io
- TCP is a protocol
  - 3-way handshake - one side tells the other it's ready for data, TCP tells it what to expect, once the connection is established, the data is sent over. The connection stays until you log off of it.
  - TCP is stateful because the connection is stable
- HTTP is also a protocol
  - HTTP is stateless
  - You ask for a thing, something gets it, it's given back, the connection is disconnected
- Web Sockets
  - Web sockets combine TCP and HTTP
  - Web sockets works similarly to TCP, but you use HTTP to accomplish it
  - It feels stateful, but is technically stateless
  - We will use socket.io. It feels a lot like events
  - Web sockets are used all over. Online chats/Slack, quick changes like amazon's quick cart update, etc., all use them.
  - Web sockets maintains the connection. Socket.io does its own thing but backs up to/defaults to web sockets.
  - Web sockets are supported by modern browsers ONLY, but socket.io lets us do these things with older browsers, too.
- Server
  - Takes a request and fulfills a request
  - Needs a listener (like `.on`) and a responder (like `.emit`)
  - Outside the server, you'll have a client, which could be a client, a server, a DB, an app, a file, whatever
    - Anyone who's able to fire an event to the server is a client in this case
    - These apps run separately from the server. Anyone can connect, send a message, and disconnect

## Demo
Do an install to write the client and the server `npm i socket.io socket.io-client`

server.js
```
'use strict;

//create server that listens on port 3000
const io = require('socket.io')(3000);

//when we connect, socket id is assigned. When socket says speak, emit out a message to everyone connected, except the person who wrote it.
io.on('connection', (socket) => {
  console.log('New Connection, socket.id);
  socket.on('speak', () => {
    console.log({payload});
    socket.broadcast.emit('message', payload);
  })
})
```
