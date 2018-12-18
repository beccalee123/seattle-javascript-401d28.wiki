## Three levels of testing:
- Unit testing
- Integration testing
- Acceptance testing

Return in place means mutate the array.

## this
- this is an instance created by a constructor
- this can be used in jquery when you're in a callback function as `$(this)`
- `this = CONTEXT`
   - then can do `this.somethingElse`

## Demo Call
```
'use strcit`;
let john = {name: 'John', age: 50};
let cathy = {name: 'Cathy', age: NaN};

function sayHello(day) {
  return `${this.name} is ${this.age} on ${day}`;
};

console.log(sayHello('Dec 1'));
//this would throw an error that it cannot read property name of undefined because it doesn't know what "this" is

//Instead...
console.log(sayHello.call(john, `Dec 1`)); 
```
//.call has set the context for the function, and thus, it works!

## Demo Apply
Works similarly to call

```
'use strict';

let person = {name: 'John'};

function sayHello(city, state) {
  return `${this.name} is from ${city}, ${state}`;
}

console.log(sayHello.apply(person, ['Seattle', 'WA']));
```
- apply works for sending through an array of parameters, in order for how they're required in the function
- It still sends context through
- React does this a lot behind the scenes

We'll need to add the jsDoc plugin to VSCode soon (it returns the parameters and return values in a comment for documentation). We'll install it globally.

## Demo Bind
```
'use strict';

let myObject = {
  foo: function() {
    console.log('foo');
  },
  bar: function() {
    console.log('bar')
  },

  baz: function(fn) {
    fn.call();
  },

  runBadly: function() {
    let self = this;
    this.baz( function() {
      self.bar(); //the this here is owned by the this.baz function. It doesn't know what it's referring to. We changed it to self, and now it's dumb.
      self.foo();
  }),
 },
   runGoodly: function() {
    this.baz( function() {
      this.bar(); //the this here is owned by the this.baz function. It doesn't know what it's referring to
      this.foo();
    }.bind(this)), //until you bind it! You are binding this internal function to this instance of this object
 },
};

myObject.runGoodly();
```
We won't have any code challenges or homework on this, but it's good to see. When we get to React, we'll use bind.this a lot!

## Objects

### Constructors

We currently just know how to write constructor functions. They look like this:

```
'use strict';

const Animal = function(name) {
  this.name = name;
  this.fur = true;
}

Animal.prototype.walk = () => {
  console.log('Walking...'); // if we moved this into the constructor instead of creating a prototype, then our dog object would now inherit this, too.
}

const Dog = function(name){
  //Become an animal
  Animal.call(this, name); //call creates an animal with this context and that name. Dog gets the animal constructor applied to it, but it CANNOT access the prototype
  this.name = this.name.toUppercase(); //would change name to uppercase
};

Dog.prototype.speak = () => {
  console.log('woof');
}

Dog.prototype.walk = () => {
  console.log('skip');
}

let Rosie = new Animal('rosie');
'rosie'; //lowercare is the instance, uppercase is the constructor
rosie.walk(); // should equal walking
let rosie = new Dog('rosie');
rosie: //should return Dog {name: 'rosie'}
rosie.walk(); //should return 'skip'
rosie.speak(); //should return 'woof'
console.log(rosie); // should return a console log of the name to uppercase


```
- Prototypes are essentially hung off of the constructor as and instance as a second class function
- If one object inherits from the other, any duplicate thing property you add to the new object will override the inherited property

Here's a breakdown:
- All objects have a higher priority than prototypes
- All objects with inherited properties will be higher priority than the original once a duplicate property is added
- Prototypes will NOT be carried over as inheritance when a new object inherits properties from the original.
  - Protoypes are helpful for creating properties for _specific_ needs. You won't want to use them if you want a property to apply to all inherited objects.
- A method is essentially a function with context

### Classes
Classes were essentially created as a response to people saying JS is a toy language. They were added in ES6
```
'use strict';

class Animal {
  constructor(name){
  }
  walk() { //these become prototypes
    console.log('walking');
  }
}

class Dog extends Animal {
  speak(){
    console.log('woof');
  }
  run() {
    super.walk(); //super is an extended class. Doing super.whatever lets you inherit in what is essentially a prototype?
  }
}

let rosie = new Animal('Rosie');

let rosie = new Dog ('Rosie'); //if we replace the previous call with this, everything still works!

console.log(rosie);

rosie.walk();
rosie.run(); //should return the same as above?
```
- super calls a method on the parent class (it essentially just invokes a function)
- For some reason, we tend to write constructors for browser side and classes for server side
- You would want to use super to override what was in the original object. It can apply the functionality from the original and add new functionality
- Essentially you use it to adjust what you want that property/function to return for your new object

### Factories & object.assign
Factories are a function that return an object (or an instance, etc.). They essentially build up objects out of other objects
```
'use strict';

const Animal = () => ({ //we use the parens outside the brackets here so we can tell it to return an object Otherwise it's in a code block and doesn't have an implicit return. Parens make anything a statement.
  walk: () => {
    console.log('walking')
  },
});

function DogFactory(name) {
  let dog = Object.assign(
    {},
    {name}, //by putting name in curlies like this, it essentially creates an object for you. You get name as a property of the object.
    {speak},
    Animal() //by having this be the last thing loaded, it'll end up on the top of the stack, this dog will inherit everything from Animal.
  );
  function speak() {console.log('woof');}
  return dog: 
}

let rosie = new DogFactory('Rosie'); // returns name, speak, walk
```
- Object.assign creates many objects for a new object
- It builds the object in the order you've assembled it
- Object.assign doesn't mutate. It returns something new.
- We won't write these, but we'll see them a ton. They're popular because in other languages you can use them to create new instances of objects without creating constructors
- This is most useful if you have a new object
- With factories, the order affects which things are overrided. If we put Animal first in the example above, then dog would inherit anything from Animal, rather than vice versa.

## List Constructor Lab

File structure:
- Index file does wiring
  - Calls into library folder to build
- Actual thing in library folder

Library:
```
'use strict'

const List = require(file path);

let myList = new List();

myList.push('Rosie');
myList.push('Atlas');
myList.push('Kona');
myList.push('Mabel');
myList.push('Weiner');

console.log(myList); //Should give output of object property numbers (as strings) and names.

let newList = myList.map((item, idx) => item.toUpperCase());

console.log(newList);
```

List:
```
'use strict';

class List {
  construction() {
    this.length = 0;
  }

  push(item) {
    this[this.length++] = item; // if we put the ++ ahead of this it would do it ahead of time rather than after
  }
  
  map(callback) {
    let result = new List();
    for(let i = 0; i < this.length; i++){
      result.push(callback(this[i], i));
    }
    return result;
  }
}

//exports to index
module.exports = List;
```
For today's lab, we'll be doing all sorts of methods on this list constructor (pop, shift, reduce, etc). We should really analyze what these methods do.
- Pop removes the last item, changes the .length, and returns what was popped
- Take note of which ones are modifying the original

## Rules of functional programming
1. No side-effects: it affects something outside of itself that was unexpected. Should't affect the outside world. Keep functions, etc. under their own control
2. Predictable. The code should do what you expect it to. You should always get the same output. 
3. Purity. When you create a function/variable it should only be used to do one thing. You shouldn't change its purpose.
4. SOC > Separation of Concerns. Functions should only do one thing. (It's ok to have multiple tasks within a function that do the same thing, like in the pop example above)

Functional programming is not a requirement of everything you do it. It's great to strive for it when you can, but it's impossible to follow these rules for _everything_. But if you have to scroll to see your function, you've probably done too much. 