## Code Review
- see video for CSS: https://www.youtube.com/watch?v=9h1dreeYpyw&index=23&list=PLVngfM2hsbi-5O_PFlsIe41qUbzMEzpD1&t=0s or https://www.youtube.com/watch?v=gw4FBBbG8wg&list=PLVngfM2hsbi-kJH9daenyDavZ-zErnhHL&index=23&t=0s (no sound)
CSS Notes:
- Main never contains content itself, it's a container FOR content
- For the warmup we should always start from the beginning
- Adding in `box-sizing: border-box;` on everything is helpful since it normalizes the box model
- Adding in `html, body { height: 100%; }` gives the body/html the full height of the viewport
- Never use actual black and actual white in your CSS since it hurts people's eyes

## Sass
- Sass becomes CSS
- It's a way of writing CSS that's easier to understand
- With Sass you can write nested selectors and it will render them as normal CSS
  - Items are nested in their parent element
- Sass has to go through a compiler
  - When you write React it compiles it for you
- You can use actual variables in Sass!
- Sass lets you adjust your colors by percentages. Cool!

Helpful links:
- https://www.sassmeister.com/
- https://sass-lang.com/

## Yesterday's Lab:
- Review the video! https://www.youtube.com/watch?v=FyuxujRfuBs&index=25&list=PLVngfM2hsbi-5O_PFlsIe41qUbzMEzpD1&t=0s or https://www.youtube.com/watch?v=S8xT6bPjQDg&list=PLVngfM2hsbi-kJH9daenyDavZ-zErnhHL&index=22&t=0s (no sound)
- Refactoring and modularizing to extremely small pieces is important for testing. Need to revisit!
- Should add `spy.mockRestore();` to testing
- Subscribers = loggers
- Event queue = events.js file

## TCP:
- HTTP: hypertext transfer protocol
  - In this case, protocol means rules
    - Http is the bucket protocol.
    - It's stateless. Doesn't remember what's been asked from session to session
    - In the letter analogy, the envolope always has the request, but the GET would be if the address was on the outside of the envelope, whereas the POST would put it on the inside
      - With GET, there are only 1000 characters allowed per string and POST can be unlimited size
    - HTTPS uses same protocol but it's encrypted
- TCP:
  - Protocol (related to UDP)
    - TCP essentially parses out data little by little so you eventually get the whole thing. It's not easy to go back tho
    - The first part sent over is typically meta data
    - TCP works with buffers!

## Lab Demo:
- We'll write a chat app using TCP
- We'll have to take a buffer, deconstruct it, and then tell it what to do
- Will need to npm install uuid (creates a unique id for each person who goes into the chatroom)
- Will use nodemon to run
```
'use strict';

const uuid = require('uuid/v4'); //need to install
const net = require('net'); //included with node
const EventEmitter = require('events'); //included with node

const port = process.env.PORT | 3000;
const server = net.createServer();

const socketPool = {} // everyone who connects with be given a socket. Two people who connect will have a socket that allows them to share info with each other
const commands = {}; // when a commmand is given this has something that will handle it

server.on('connection', ((socket) => {
  let id = uuid();
  socketPool[id] = {
    id: id,
    nickname: `User-${id}`,
    socket: socket,
  };
  console.log('connection from', socket.id); //could delete after top portion of this function is written
  socket.on('data', (buffer) => {
    console.log(buffer);
    console.log(buffer.toString());
    dispatchAction(id, buffer);
  });
});

const dispatchAction = (userid, buffer) => {
  let entry = parse(buffer);
  if(entry && typeof commands[entry.command] === 'function') {
    commands[entry.command](entry, userid);
  }
}

const parse = (buffer) => {
  console.log(buffer.toString());
  let text = buffer.toString().trim(); // trim gets rid of the return character in the buffer
  if(! text.startsWith('@')) {return null;}
  let [command, payload] = text.split(/\s+(.*)/); // this regex handles before and after the white space. Will split from that point. It will give you the first thing, and then everything after the space.
  let [target, message] = payload.split(/\s+(.*)/);
  console.log({command});
  console.log({payload});
  console.log({target});
  console.log({message});
  return {commande, payload, target, message}; // this object will return key value pairs
};

commands['@all'] = (data, userid) => { //this is an object with properties we can call
  console.log(data);
  console.log(userid);
  for(let connection in socketPool) {
    let user = socketPool[connection];
    user.socket.write(`<${socketPool[userid].nickname}>: ${data.payloaf}\n`);
  }
};

commands['@nick'] = (data.userid) => { // command to create a nickname
  socketPool[userid].nickname = data.target; //target is always the first word after the event
  socketPoll[userid].socket.write(`you are now known as ${data.target}`);
}

// People will connect X
  // give them an id X
  // put them in some kind of a list X

// People will talk
  // Consume packets of data < this is the main point of this assignment
  // Interpret what they meant
  // @nickname Fred would find this person
  // @all Hi there would send this message to everyone
  // Do something cool
  // Either messing with the list or...
  // Sending out the words

server.listen(port, () => {
  console.log('server up on', port);
});
```
- On mac, connect with `nc localhost 3000`. `nc` lets you connect with other servers?

## Today's Lab
- Fire up, make other commands, then work on modularizing
- We will do a LOT of modularizing in this course

## Object Spread Demo
```
'use strict';

//Object by reference and spread

let people = ['john', 'cathy'];

let peopleCopy = [...people];


let peopleCopyInPlace = people;

peopleCopyInPlace.push('Zach');

console.log(people);
console.log(peopleCopy); //this is a copy of the people array. New data gets pushed to the actual array, but the copy array (spread) stays untouched.

let peopleCopy2 = [...people, 'Zach'];
// ^ the above would manipulate the copy in place

//In functions:

function test(id, ...stuff){
  console.log(id);
  console.log(stuff);
}

test(77, 'John', 'Cathy', 'Zach');

let family = {
  people: ['john', 'cathy', 'zach'],
  pet: 'Rosie',
  cars: ['Terrain', 'Mazda']
}

let familyCopy = {...family};

console.log(familyCopy);
console.log(family);

let familyCopy = {...family, pet: 'Rocky'} // this would change the pet in the object, so Rosie would be replaced with Rocky

let familyCopy = {... family, pet: 'Rocky', cars: [...family.cars, 'Ford']}; //would add an item to the array within the object

let familyCopy = {...family, house:'not paid for'}; // would add a new property

let familyCopy = {...family, pet:['Rosie', 'Rocky']}; // would add Rocky & Rosie to an array and replace the single property of Rosie in the object

```