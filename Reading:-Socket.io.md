## What is Socket.io?
- Socket.io is a library that enables real-time, bidirectional, and event-based communication between the browser and the server.

## What is consists of
- A node.js server
- A JS client library for the browser

## Main Features
- Reliability
  - Works even with proxies and load balancers, as well as personal firewalls and antivirus software
- Auto reconnection support
  - It will try to reconnect forever (unless otherwise instructed)
- Disconnection detection
  - Timers are set on the server and client without timeout values shared during the connection handshake. The timers require any subsequent client calls to be directed to the same server. This lets the client and server know when the other isn't responding anymore.
- Binary support
  - Allows serializable data structures to be emitted like ArrayBuffer and Buffer
- Multiplexing support
  - Allows you to create several namespaces, which act as separate communication channels, but share underlying concerns
- Room support
  - You can define arbitrary channels called Rooms that sockets can join and leave. You can also use these to send notifications to groups of users.

---
Notes from the [socket.io docs](https://socket.io/docs/)
