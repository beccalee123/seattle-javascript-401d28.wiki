## What is a namespace?
The namespace can be assigned different endpoints or paths to your sockets. 

## Why use them?
Using namespaces helps minimize the number of TCP connections while allowing you to separate the concerns within your app by introducing separation between communication channels.

## Specifics:
- Default namespace: much like the default with routes, `/` is the default namespace in socket.io. 
  - identified with `io.sockets` or `io`
- Custom namespace: set up like `let nsp = io.of('./my-namespace);`, use an event listener and emitter in tandem
  - this does NOT alter the URL of the underlying transport
- Rooms: rooms allow you to define arbitrary channels that sockets can `join` and `leave`
- Default room: each socket automatically joins a room identified by the auto-generated socket-id
