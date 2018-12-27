# Event Driven Programming Cheat Sheet

## What is event driven programming?
Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision.

## Concepts Used:
- Event handlers (callback functions that are run when an event is triggered)
- A main loop that listens for event triggers and calls the event handlers

## EventEmitters
Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called. All objects that emit events are members of EventEmitter class. EventEmitter has an emit method that we we use to trigger the event. 

## Accessing EventEmitters
We access the EventEmitter class through the events module. Once imported we’ll need to create a new object from the class to start using it.

## Removing Event Listeners
To remove event listeners in EventEmitter we can use the removeListener or removeAllListeners method. It’s important to note that in the EventEmitter that comes built-in with Node you must pass a reference to the exact function you wish to remove when using the removeListener method. This means wherever you wish to remove the event, you’ll need to make sure the function is able to be referenced from that place in your code. For this reason it is often best to name your event handling functions and declaring them before you register the event listener, as opposed to leaving them anonymous.

---
Based on: [Event-Driven Programming in Node.js by Robert Lane](https://alligator.io/nodejs/event-driven-programming/)