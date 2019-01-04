## Single Responsibility Principle:
- Every module or class should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated by the class
- Cohesion: used to describe how relevant code segments within a class are to each other.
- Coupling: Similar to cohesion, coupling is used to describe how linked modules of an application are to each other
- Robustness: Used to describe how well a computer system or algorithm can handle malfunctions or mistakes in the codebase
- A class should only have one reason to change
- Basically shoots to have each function do just one thing

## Tips for lightning talks:
- Keep text minimal > people will read rather than listen
- Use images whenever possible to help people understand

## Code Review:
- **TODO: ADD VIDEO LINK**
- Broadcast.emit is used so everyone but you receives the event
- Emit on its own goes to everyone, including you.
- The server, the logger, and the app all operate on their own so we don't need to import the files. JUST the libraries we use.
- Can be used as a hub for activity.
- For example, with bookapp, the save function could be logged in logger. If the db changes and the cache needs to be cleared it needs to hear the event and rerun, etc. 

## Socket.io, Rooms, and Namespaces
- We'll be using these concepts for our queueing server over the weekend, too
- `http://localhost:3000/books`
  - `/books` is the path
  - in express, `app.get('books')` is a route
  - `http://localhost:3000/books?ID=7` is a query string (specific rule or info)
    - address, path, optional query string
-  `http://localhost:3000/codefellows`
  - In socket.io, the `codefellows` part of that is the namespace
  - On the server, the slash is assumed
  - In socket.io, the `/` on its own is the default namespace
  - When you add the `/codefellows`, you've entered the codefellows namespace
  - The URL can have n namespaces
  - Rooms can exist inside of a namespace. You can have n rooms
    - We could add a room for students or instructors to this
    - In slack, our channels are rooms. Slack uses socket io!
- Inside a server there can be many namespaces. Inside the namespace there can be many rooms. You can connect to multiple namespaces within the server and join multiple rooms
- You may not join more than one room at a time. You can switch rooms but only use one at a time
- Today we'll be using rooms as events?

## Demo
- Server code should be pushed up to repo
- Depending on which room you're in, you'll hear different responses to events

instructors.js file
```javascript
const io = require('socket.io-client');

const instructorSocket = io.connect('http://localhost:3000/codefellows');

instructorSocket.emit('join', 'instructors', (data) => {
  console.log(data);
});

instructorSocket.on('eat', payload => {
  console.log('ALL CF', payload);
});

instructorSocket.on('grade;, payload => {
  console.log(payload);
});

```
app.js file
```javascript
'use strict';

const io = require('socket.io-client');
const faker = require('faker');

const socket = io.connect('http://localhost:3000');
const codefellows = io.connect('http://localhost:3000/codefellows');

setInterval (() => {
  let thing = faker.hacker.noun();
  socket.emit('hi', 'hello world');
  codefellows.emit('lunch');
  codefellows.emit('homework', thing);
}, 1000);

```
student.js file
```javascript

'use strict';

const io = require('socket.io-client');

const socket = io.connet('http://localhost:3000');
const studentSocket = io.connect('http://localhost:3000/codefellows');

socket.on('greet', payload => {
  console.log(payload);
});

studentSocket.emit('join', 'students', (data) => {
  console.log(data);
});

studentSocket.on('eat', payload => {
  console.log('ALL CF', payload);
});

studentSocket.on('grade;, payload => {
  console.log(payload);
});


```
- Today we'll use namespaces but NOT rooms
- App runs and exports numbers and letters (in order)
- The react app will be provided (with a URL), and it will hear the events from the server
- We'll have a server with two namespaces (numbers and events)
- Very similar to the instructors and students setup
- We will be writing the server, the app is the provided react app
- We should be able to open the URL, run the app, and see things changing
- We will NOT have a logger. It's basically part of the app


Timebox whiteboard practice to 30 minutes/person.
Meet with Lena, Michael, Brent, before starting on lab.
