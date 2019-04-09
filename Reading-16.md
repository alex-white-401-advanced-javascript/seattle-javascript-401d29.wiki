# Event Driven Applications

## Node.js event emitter explained

* Node.js core API is based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.
* All objects that emit events are members of EventEmitter class. (EE = require('events'))
* When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously.

## Event-Driven Programming in Node.js
#### Event-Driven Programming makes use of the following concepts:
* An Event Handler is a callback function that will be called when an event is triggered.
* A Main Loop listens for event triggers and calls the associated event handler for that event.

### EventEmitter
* We access the EventEmitter class through the events module. Once imported we’ll need to create a new object from the class to start using it.

* const EventEmitter = require('events').EventEmitter;
* const myEventEmitter = new EventEmitter;