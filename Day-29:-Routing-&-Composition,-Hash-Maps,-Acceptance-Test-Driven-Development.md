## Acceptance Test Driven Development / ATDD
- Brings users into the test design process before code is started
- Ensures ALL project members are clear on full project scope
- Failing tests provide quick feedback
- Dev focused
- Does the system do what it's supposed to do?
- 3 steps:
  - Discuss
  - Develop
  - Deliver, then repeat
- Tests earlier

## Recursion:
- Check this out for good practice: https://www.geeksforgeeks.org/recursion/
- When you're getting deep into nested loops, it's a good sign that recursion may help

## Hash Tables
- Obj{}, set(), and map() are all hash tables under the hood
- Hash tables contain buckets. Buckets can hold n values.
- Have to declare the number of buckets
- If you knew which bucket an item was is, you could find an item in a single lookup
- You can use hashing algorithms and you'll get the same bucket number back every time
- The hashing should be enough to be unique
- When two items have to go in the same bucket, it's called a collision
- Inside of a bucket, if you have a collision, you'll create a linked list
- The lookup is O(1), assuming you won't have collisions
- The accepted number of buckets in a hash table is 1024
- Hash tables will always be O(1) if you have a lookup
- Not great for storing big data. Good for transitional storage
- We don't use hash tables *specifically* in JS, but we do use similar functionality in set and map
- If you hear the word dictionary in an interview, people are probably referring to hash tables

## Hash Table Demo
```js
const util = require('util');

class Hashmap {
  constructor(size){
    this.size = size;
    this.map = new Array(size);
  }
  // Turn the key (can be anything) into a number
  // That number will be 0 - this.size
  hash(key){ 
    return key.split('').reduce((acc, val) => acc + val.charCodeAt(0), 0) % this.size;
    /////OR/////
    let chars = key.split('');
    let aggVal = chars.reduce((acc, val) => acc + val.charCodeAt(0), 0);
    return aggVal % this.size;
  }

  set(key, value){
    let hash = this.hash(key);
    if(! this.map[hash]) {this.map[hash] = [];}
    this.map[hash].push({[key]:value});
  }

  has(value){
    let hash = this.hash(value);
    return this.map[hash].contains(value);
  }
}

let myHash = new HashMap(6);
myHash.set('John', 'Dad');
myHash.set('Cathy', 'Mom');
myHash.set('Zach', 'Son');
myHash.set('Allie', 'Daughter');

console.log(util.inspect(myHash, {showHidden: false, depth:null}));
```

## React Demo
- Remember to break down problems into the smallest pieces
- Target groups, then find subgroups
- Start video around 12pm
- value props are things
- function method/props
- children props
- When methods are inside classes, they must be arrow functions in order to bind
- Reminder, !! makes things boolean

## Routing Demo
- Add react-router-dom dependency

on index.js add...
```js
import {BrowserRouter} from 'react-router-dom';

function Main() {
  return(
    <BrowserRouter>
      <App />
    </BrowserRouter>
  )
}
```
- Everything inside of app now has the ability to do routing

header.js file
```js
import React from 'react';
import {Link} from 'react-router-dom';

const Header = (props) => {
  return (
    <header>
    <nav>
    <ul>
    <li><Link to="/">Home</Link></li>
    <li><Link to="/stuff">Stuff</Link></li>
    </header>
  )
}
```
- Would then include header in the app
app.js
```js
import React from "react";
import {Route} from 'react-router-dom';
import Header from "./header";

const Home = () => <h1>Home Page!</h1>;
const Stuff = () => <h1>Stuff goes here...</h1>;

class App extends React.Component {
  render() {
    return (
      <>
        <Header />
        <main>
          <Route exact path="/" component={Home}/>
          <Route exact path="/stff" component={Stuff}/>
        </main>
      </>
    )
  }
}

```
- JAM Stack is JavaScript, APIs, and Markup

## Lab
- Make a new folder for the if component. Use it to do stuff
- If it's great, you could put it on npm
- Modal will either be rendering or not
- Look at yesterday's star wars demo to figure out how to create the decks and cards
- For weekend project, will need to inspect the existing city explorer to grab CSS and look at API calls