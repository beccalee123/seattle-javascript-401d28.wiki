## Code Challenge Repo Setup:
When code challenges are data structures:
- When we get data structure challenges, we'll add these to our data structures and algorithms folder
- Make folder with challenge name
- Create index file, test file, other folders as needed (for example, another index file in a node file)
- When we have code challenges to _extend_ the data structure, we'll add that method in the actual data structure challenge folder
When code challenges are new things related to data structures:
- Should go in either a new folder in the related data structures folder and call it in
When code challenges are unrelated to the data structures challenges:
- Create new folders in their grouped folder
- Need to move initial code challenges into a new arrays folder within this folder and put the rest of this week's challenges in that folder as we do them (could probably just change the 401 folder name to algorithms)
- To only run tests for your specific challenge, enter `npm test filepath`
- Config files should all go in the root of the data structures and algorithms folder
- Should make assets folder for inner folders
- Should only have config files in root
Overall:
- Be organized and be consistent!

## Event Loop
- The event loop is what makes JS special. It's the heart of V8 and what makes our language tick
- The event loop is part of what makes JS so fast.
- The event loop is how JS processes our commands

## Hoisting:
- How the compiler looks at your code. It hoists declarations to the top.
- Declarations get run first
- Code is run top to bottom/in the order you run it
- The stack is run LIFO
- The stack is run with a callstack

## Async:
- Callback
- Promises (like API calls)
- Set time out
- DB Queries
- Async items in the call stack get sent over the callback queue until they can run
  - Callback queue is FIFO
  - The event loop will work though the callstack until it's empty, THEN move over to the callback queue, and do a callstack on each item in the callback queue.
  - Callstack is synchronous (it's blocking). Async doesn't care!
- Async can work to our advantage! For example, in city explorer, we could fire off all of our API calls at once. Other languages don't allow you to do this (or historically haven't) and had to wait for each to finish

## Callbacks & Error First Callbacks & Async Callbacks Demo:
```
'use strict';

//Some context for how we use client and server
function add(a,b) {
  return someoneElseAddThese(a,b);
} //this would be the server

add(1,3); //this would be the client

//CALLBACK: I want you to do something, and when you're done, do stuff...
//In other words, I'm giving you a function to run when you are finished

let myCallback = (data) => { //when we pass in data, we're creating a function which can be transferred and used elsewhere
  console.log('callback got some data', data);
};

let useTheCallback = (cb) => {
  let text = 'some randome text';
  console.log('Calling the callback')
  cb('text');  
  console.log('Back from the callback')
};

useTheCallback(myCallback);

//Error first call back - this is a type of design pattern

//this version kills the program
let errorFirstCallback = (err, data) => {
  if(err) {throw err;}
  console.log({data});
};

let useErrorFirstCallback = (cb) => {
  let text = 'Rando Text';
  console.log('calling the callback');
  cb('You messed up', null);
  console.log('Back...');
};

// this version doesn't
let errorFirstCallback = (err, data) => {
  if(err) {console.error(err); return;}
  console.log({data});
};

let useErrorFirstCallback = (cb) => {
  let text = 'Rando Text';
  console.log('calling the callback');
  cb('You messed up', null);
  console.log('Back...');
}

useErrorFirstCallback(errorFirstCallback);

//Async callbacks

let asyncCallback = (err, data) => {
  if(err) {throw new Error(err);}
  setTimeout( //this is asynchronous
    () => console.log({data}), 500
  );
}

let useAsyncCallback = (cb) => {
  let text = 'Random Text';
  console.log('Calling Callback');
  cb(undefined, text);
  console.log('Back from the Callback');
};

useAsyncCallback(asyncCallback);
//When we call this, it calls it, comes back, waits 500ms, comes back

```
- Need to think about who's serving who. The client always asks, the server always serves
- With JS we can declare functions as parameters. Other languages can't do that!!!
- Throwing and error stops the code. The WHOLE program stops.
- Often we'll do a catch error instead of an error throw
- Callbacks basically say, do your thing, then call my function
- Callbacks CANNOT return. They _just_ run. You can never inspect what comes back from the callback

## Promises & Demo
- Do your thing and give me back the thing I ask for.
- They essentially say I will deal. (whereas a callback says you will deal)
- Reading promises is easier than reading callbacks
- If callbacks depend on each other you have to nest them. It becomes callback hell. But you HAD to do it this way before promises existed.

```
'use strict';

let task = (stuff) => new Promise ((resolve, reject) => {
  if(stuff) {
    resolve({stuff});
  } else(reject('bad'));
});

task('john') //if you took our the parameter, you would get a catch error 
  .then (data => console.log(data))
  .catch(console.error); //could also do .catch( err => task(err)); but then more data would return 'bad' instead of 'john'
  .then(moreData => console.log('more data', moreData));

let stuffToDo = [];
for(let i = 1; i <= 10; i++){
  stuffToDo.push(task(Math.random()));
}

console.log(stuffToDo);
//This would return an array of promises, but you can't access them since the code isn't resolved!

Promise.all(stuffToDo)
  .then(things => console.log(things))
  .catch(console.error);

//this will give you an usable array of promises

```
- Whatever .then returns goes into the next parameter
- Promises became a big part of JS about a year and a half ago. They were introduced earlier, but were buggy

## Ascync & Await Demo

```
'use strict';

let request = (url) => {
  return JSON.stringify({foo: 'bar'});
}

async function getData(url) {
  let result = await(request(url));
  console.log(result); //you wouldn't be able to return result here and then console log it. The promise would be pending
}

getData('url'); 

```
- Async and await is basically syntactic sugar for promises
- It's a different way of writing a promise, and it feels a little more top down as you read it. It makes it feel more like a callback. Regardless, it has to be treated like a promise.
- It's great for readability, but it's not necessary and can be harder to keep track of

## File Reading Demo
**this will be in our lab tonight**
- fs is a library built into node and it has great docs. Lots of good examples of how to use them
- util is another library built in to node. It can do a bunch of stuff, including promisify

```
`use strict`;

const fs = require('fs');
const util = require('util');

const theAwesomeFileReader = util.promisify(fs.readFile); //promisify takes any promise first callback and turns it into a promise?

fs.readFile('file path', (err, data) => {
  if(err) {throw:err;}
  console.log(data.toString); //returns the buffer version of the file if you don't add toString

  fs.readFile('file path', (err, data) => {
    if(err) {throw:err;}
    console.log(data.toString); //should return the callback file here. If we ran this whole chunk outside of this, the event loop would throw both into the callback queue, and it wouldn't necessarily return them in order. The nesting determines the order.
  }
})

theAwesomeFileReader('filename') //this version is preferred over the above I think?
  .then(data => console.log(data.toString()))
  .catch(console.error);

```
## Testing Promises and Callbacks
```
**TODO: add callback.test.js demo code!**
```
- Since callbacks can't return anything, the testing has to happen inside of it. You then use the done function to kill the test.
- Testing callbacks _requires_ a done function
- Promises do NOT need done, but you MUST return a promise
  - The test is killed after the .then or .catch is run

## Mocks
- A mock is a fake version of something
- Mock is a part of jest
- When you're writing tests, you won't want to test the file system, because it's not indicative of your code quality. You know it's going to work.
  - Additionally, Travis may not be able to read or access the files on your system. So you might get broken tests!
- `jest.mock('fs')` will give you a mock version of what fs would give you. 
  - But be sure you have that file there and you're using the right name for it!
- Mocks are essentially used for 3rd party systems that a testing environment may not have access to. This allows us to test what we write and not functionality of things we know already work.
- It's good practice to leave your mocks behind so people can use them

## Lab
- Be sure to write tests
- Write a test file for each one

