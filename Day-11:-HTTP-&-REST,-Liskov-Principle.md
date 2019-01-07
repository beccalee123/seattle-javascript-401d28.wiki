## Housekeeping
- It's good that we want to finish, but we also need to timebox things. Need to timebox warmup, daily code challenge, and design challenge
- Warmups are pass/fail. If you give it an hour and really try, you should get a complete grade
- Stacked learning isn't based on completion!
- Be sure to timebox whiteboarding to 45 minutes on the code challenge

## Liskov Substitution Principle
- One of the SOLID principles. This is the Liskov Substitution Principle
- They help us write code that is maintainable, robust, and reusable
- Objects of a superclass shall be replaceable with the objects 
- 3 rules:
  - No new errors should be thrown by the subtype
  - New subclasses extend without replacing the functionality of the superclass
  - Any superclass item should be able to be replaced with its subclass items without errors. Does everything in the superclass apply to its subclass

## Code Review:
- Publishers:
  - Event
  - Tells the queue something happened but it doesn't know who needs to know it
  - Includes the source of the event, the event itself, and some data
  - Makes a packet:
  ```
  {
    Q: 'Database';
    E: 'Added';
    PL: {id: 773};
  }
  ```
- Queue:
  - Takes the event, and shouts it out to whoever is connected to me
  - Queue will take apart the message and break it apart, figure out what info is meaningful to the client
  ```
  {
    Q: A namespace
    E: A room
    PL: PL
  }
  ```
  - Send to namespace to client in the event room for that payload

- Clients:
  - The clients hear the queue shouting the event (if they're subscribed to it)
  - If it cares about the event, it'll read the payload and do some work. If not, it just flies by.
  - Connect to a namespace, join an event/room (or multiple events/rooms! In this case you'd have a socket in each, so you'd have 2 different connections)

Client 2: This one is logger
```javascript
'use strict';

const Connection = require('Subscriber lib file path');
const databaseQueue = new Connection('database');

databaseQueue.subscribe('delete', (payload) => {
  console.log('DELETE', payload);
});

databaseQueue.subscribe('create', (payload) => {
  console.log('CREATE', payload);
});

```
Client 1: This one is network. When server says attack, this will hear it.
```javascript
'use strict';

const Connection = require('subscriber lib file path');
const networkQueue = new Connection('network');

networkQueue.subscribe('attack', (payload) => {
  console.log('Shields Up!', payload);
});
```
Subscriber Lib:
```javascript
'use strict';

const io = require('socket.io-client');

const SERVER = process.ENV.Q_SERVER || http://localhost:3000;

class ClientConnector {
  constructor(q){ // q is a socket.io namespace
    this.q = q;
  }
  
  subscribe(event, callback){
    const socket = io.connect(`${SERVER}/${this.q}`);
    socket.emit('subscribe', event, (err, callback) => {
      if(err) {console.error(err);}
      else { console.log(status);}
    });
    socket.on('trigger', callback);
  }
}

module.exports = ClientConnector;

```
Server
```javascript
'use strict';

const Q = require('Server lib filepath');

Q.start();

const db = new Q('database');

db.monitorEvent('create');
db.monitorEvent('update');
db.monitorEvent('delete');

const network = new Q('network');
network.monitorEvent('attack')
network.monitorEvent('delete');
```
Server Lib:
```javascript
'use strict';

const Server = require('socket.io');

class Queue {
  constructor(q) {
    this.name = q;
    this.events = new Set();
    this.q = Queue.io.of(`/${q}`);
    this.q.on('connection', socket => {
      socket.on('subscribe', (event, callback) => {
        if(this.events.has(event)){
          socket.join(event);
          callback && callback(undefined, `Subscribed to ${event} in ${this.name}`);
        }
      });
    });
  }

  static start() { //static is a method on the class, but not something the instances can see
    const PORT = process.ENV.Q_PORT || 3000;
    Queue.io = new Server(PORT);
    Queue.io.on('connection', socket => {
      socket.on('publish', message => {
        let {queue, event, payload} = message;
        Queue.io.of(queue).to(event).emit('trigger', payload);
      });
    });
    console.log('Q is up on', PORT);
  }

  monitorEvent(event){
    this.events.add(event);
  }
}

module.exports = Queue;

```
Publisher File
```javascript
provided
```

Publisher Lib:
```javascript
'use strict';

const io = require('socket.io-client');
const SERVER = process.env.Q_SERVER || 'http://localhost:3000';

class Publisher {
  constructor() {
    this.q = io.connect(`${SERVER}`);
  }

  publish(queue, event, payload){
    let message = {queue, event, payload};// this sets up keys for KVPs
    this.q.emit('publish', message);
  }
}

module.exports = Publisher;

```
## ReST
- Representational State Transfer
- Resource 'has' state
- Hard to transfer data with HTTP because it's stateless
- HTTP:
  - Browsers can only do these two
    - GET 
    - POST- Posting from the browser doesn't necessarily mean you're creating a resource
  - The protocol supports others, though
    - PUT- replace
    - PATCH - update 
    - DELETE/DESTROY (HTTP uses delete, but on servers we implement as destroy) 
- REST > Server to Server:
  - GET > READ
  - POST > CREATE
  - PUT/PATCH  > UPDATE 
  - DELETE/DESTROY > DELETE
- APIs are a way for REST to work
- It's essentially a server that a developer has put up in front of a DB
- You should NEVER be able to change that server as an outside user
- We will be working on the middleware layer
- There is a format for this!
  - SWAPI is a great example
  - Get back some sort of status code, server tells you what it can do (like GET, HEAD, etc), then gives you count, next, previous, etc, (just check out the example)
## API Demo
- We'll use JSON server. It basically lets you create an API out of thin air
db.json file
```
{
  "posts: [
    {
      "_id": 1,
      "title": "REACT Rocks!",
      "author": "John",
      "article": "React is really cool, trust me"
    },
    {
      "_id": 2,
      "title": "JS is hard sometimes",
      "author": "John",
      "article": "No it's not"
    },


  ]
}
```
- run `json-server --watch db.json`
- then can go to the specific local host and check out what's happening
- In another tab/window in terminal, `http http://localhost:3000/posts`
  - This goes to server, brings back headers and all the data
- To delete... `http DELETE :3000/posts/1`
  - This prints out an empty object since the thing you're requesting no longer exists
  - It's also been deleted from the file!
- If we just entered `echo '{"title":"weather in seattle", "author":"Brook", "article":"It sucks but nobody complains"}'` it would print it out in terminal
   - Might be a good idea to test your json in a json formatter
- To post... enter `echo '{"title":"weather in seattle", "author":"Brook", "article":"It sucks but nobody complains"}' | http POST :3000/posts` 
  - POST always adds a new thing
- To put... enter `echo '{"title":"WEATHER IN SEATTLE", "author":"Brook", "article":"It sucks but nobody complains"}' | http PUT :3000/posts/3` 
  - PUT always updates a specific record

## LAB
- Swagger lets us document APIs: https://swagger.io/.
  - It is basically THE way to write API documentation
- Use swagger editor since it lets you export JSON
- See end of class video for John's walkthrough of the swagger demo
- As you add more routes to your server, you'll update documentation.
- Be sure to write your docs in JSON (yaml is a jerk about spacing)

## Express Server Demo
(this will be a stretch goal)
`npm install express ejs superagent`
```
'use strict';

const superagent = require('superagent');
const express = require('express');
const app = express();

const API = 'http://localhost:3000';

app.set('view engine', 'ejs');

app.get('/', homePage);

function homePage(req, res){
  //get posts from the json-server
  superagent.get(`${API}/posts`)
  .then(data => {
    res.render('page', {page:'list', title:'Posts', items:data.body});
  }
}

app.listen(8080, () => console.log('hello from 8080'));
```
Make: views folder > pages folder > page.ejs > list.ejs

page.ejs
```
<!DOCTYPE html>
<html>
  <head>
    <title><%= title %></title>
    <
</html>
```
list.ejs
```
<h2><%= title %></h2>
<section class="deck">
  <% items.forEach((item) => {%>
    <header>
      <h2><%= item.title %></h2>
      <span><%= item.author %></span>

//... didn't finish this. John's quick!
```



