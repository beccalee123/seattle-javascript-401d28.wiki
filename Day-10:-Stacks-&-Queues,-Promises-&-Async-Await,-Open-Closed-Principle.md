## Housekeeping
- Front row will start being our go-to video capture system. Youtube will eventually be phased out
- Good idea to add our lightning talks to our resumes- yes, even the ones from class!
- Shredfellows.ccs.net is a great resource for practicing code challenges

## SOLID principle: Open/Closed
- Software should be open for extension and closed for modification
- Easy to extend without needed to refactor legacy code
- A well-written class shouldn't have to be updated in multiple spots
- You will want to keep your code closed, you can extend it, but won't want to open up the code in order
- We've done this with the commands in our chat app
- Also with our classes lab
- We use a lot of these patterns in our coding without calling them out

## Warmup 4 Demo

Promises version
```javascript
'use strict';

const superagent = require('superagent');

let fetchPeopleWithPromises = () => {
  return superagent.get('http://swapi.co/api/people');
  .then(response => {
      let wholeThing = response.body; //Don't *need* this, but it will help us use debugger
      return response.body.results.map(person => {
        return superagent.get(person.url);
      });
  })
  .then(peoplePromises => {
    let foo = true; //another break point. Should see an array of requests at this point. They're promises.
    return Promise.all(peoplePromises)
      .then(people => {
        let foo = true; //another break point. Should see an array in of the objects for each individual person
        let names = [];
        for(let data of people){
          names.push(data.body.name);
        }
        return names;
      })
  })
  .catch(console.error);
};

fetchPeopleWithPromises()
  .then(people => console.log('Promise', people));

```
Async & Await version
```javascript
'use strict';

const superagent = require('superagent');

try{
  let fetchPeopleWithAsync = async () => {
    let peopleSet = await superagent.get('https://swapi.co/api/people');
    let people = (peopleSet.body && peopleSet.body.results) || []; // people will be either body & results, or an empty array in case we don't get results.
    let peopleRequests = people.map((person) => {
      return superagent.get(person.url);
    });
    let swapiNames = await Promise.all(peopleRequests)
      .then(people => {
        let names = [];
        for(let data of people) {
          names.push(data.body.name);
        }
        return names
      });
    return swapiNames;
  }catch(error) {console.error('There was a problem', error);}
};

fetchPeopleWithAsync()
  .then(names => console.log('Async', names);
```
- We can use the code editor debugger to inspect what we're receiving by adding a breakpoint
- We can do our warmups AFTER lab. Don't need to squeeze them in before. They're practice.

## Stacks & Queues
- With the JS event loop, stack is the call, queue is the callback.
- We will be building stacks and queues using linked lists
- These are processors, not storers
### Stacks 
- You can push onto the stack and pop off of the stack
- LIFO
- Peek shows you what's at the top
- 0(1) since you only ever work with the top item. The only operation is popping something off. You never can look in the stack.
### Queues
- FIFO
- Can enqueue (add)
- Can dequeue (take something off)
- Peek (see the item at the top)
- Front = what's about to come off
- Rear = last thing added/last to come off
### Demo
Demo is with arrays for ease of explanation
Stacks
```javascript
'use strict';

class Stack{
  constructor() {
    this.stack = new Array();
    this.top = null;
    }
    
  peek(){
    return this.top;
  }

  push(value){
    this.stack.unshift(value); //we'll need to say the new value is the head and the old value is now next
    this.top = value;
  }

  pop(){
    let value = this.stack.shift();
    this.top = this.stack[0]; //have to reset top for peek function to keep working
    return value;
  }
  
}

module.exports = Stack;

```
Tests
```javascript
'use strict';

const Stack = require('../stack.js');

describe('stack', () => {
  it('creates an instance', () => {
    let stack = new Stack();
    expect(stack instanceof Stack).toBeTruthy();
  });
  
  describe('peek', () => {
    it('returns null on an empty stack', () => {
      let stack = new Stack();
      expect(stack.peek).toBeNull();
    });

    it('returns the last item added to the stack', () => {
      let stack = new Stack();
      stack.push(1);
      expect(stack.peek()).toEqual(1);
      stack.push(2);
      expect(stack.peek()).toEqual(2);
    });
    
    it('returns the last item added to the stack', () => {
      let stack = new Stack();
      stack.push(1);
      expect(stack.peek()).toEqual(1);
      expect(stack.peek()).toEqual(1);
    });
  });

  describe('pop', () => {
    it('returns and removes the top item from the stack', () => {
      let stack = new Stack();
      stack.push(1);
      stack.push(2);
      stack.push(3);
      expect(stack.pop).toEqual(3);
      expect(stack.pop).toEqual(2);
      expect(stack.pop).toEqual(1);
    });

    it('following a pop(), points to the new head of the stack', () => {
      let stack = new Stack();
      stack.push(1);
      stack.push(2);
      stack.push(3);
      stack.pop();
      expect(stack.peek()).toEqual(2);
    });
  });

  describe('push', () => {
    it('adds a value to the top of the stack', () => {
      let stack = new Stack();
      stack.push(1);
      expect(stack.peek()).toEqual(1);
      stack.push(2);
      expect(stack.peek()).toEqual(2);
      stack.push(3);
      expect(stack.peek()).toEqual(3);
    });
  });

});

```
Queues - 
```
class Queue {
  this.q = new Array();
  this.front = null;

  peek() {
    return this.front;
  }

  enqueue(value){
    //put in the rear of the queue
  }

  dequeue(){
    //remove the first one
    //set front to the next one
  }
}
```
## Lab: Q Server
- We'll have website, db, cache, logger (we're not building these, they're just clients to our server)
- We'll have a server
  - That will have a number of namespaces. We can call them whatever
  - Use a config file (ENV) to say what we're using
  - Inside the Q we'll have events 
    - The clients will connect to namespaces and subscribe to rooms
    - If subscribed to a room, should feel like an event to the client but be a room to us
      - as publish event, will have a payload of event, q, and payload
- Essentially we're building a communications system
- The q server will be the crux of this lab
(**WATCH THE VIDEO FOR THIS. NOTES AREN'T CLEAR**)

## What the Q Server does:
- Knowing that there could be thousands of clients and thousands of event types, can't possibly handle them all at once.
- You can join the network queue and essentially subscribe to the specific event categories they care about
- We'll be creating a server and a file that the server will use?
- We can use the same basic structure from John's example, then later we can update
- Hard code first, .ENV later!
- The server will dynamically account for namespaces
- The publisher will publish into one of the Qs with the event type and related data
- We'll run all this stuff similarly to how we've been doing our other lab this week (open terminal, run each file in a different window or tab)
- Publisher is just there to trigger stuff
- Testing:
  - You can test the class?
  - You can test a function
  - You can't test if your event was heard
