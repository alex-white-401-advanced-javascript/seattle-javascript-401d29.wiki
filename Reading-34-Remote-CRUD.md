# Remote CRUD

## Tips and tricks

### Naming Convention
* https://decembersoft.com/posts/a-simple-naming-convention-for-action-creators-in-redux-js/
* https://tech.affirm.com/redux-patterns-and-anti-patterns-7d80ef3d53bc
#### A Simple Naming Convention
* The English language has two similar words, affect and effect.
* Effect is most commonly a noun that means the result of an action
* Affect is most commonly a verb that means to make a difference
* When dealing with asynchronous web applications, your actions should generally describe effects. That is, your action should describe a change that has happened in your system.

### Configure a Store
* To configure a `store` we have to make major considerations on which middleware to use. There are several libraries out there, but the most popular ones are:
#### Perform Asynchronous dispatch
* redux-thunk (https://github.com/gaearon/redux-thunk)
* Redux Thunk middleware allows you to write action creators that return a function instead of an action. The thunk can be used to delay the dispatch of an action, or to dispatch only if a certain condition is met. It incorporates the methods dispatch and getState as parameters.
* redux-saga (https://github.com/redux-saga/redux-saga)
* redux-saga is a library that aims to make the execution of application side effects (e.g., asynchronous tasks like data fetching and impure procedures such as accessing the browser cache) manageable and efficient. It's simple to test, as it uses the ES6 feature called generators, making the flow as easy to read as synchronous code.
* redux-observable (https://github.com/redux-observable/redux-observable)
* redux-observable is a middleware for redux that is inspired by redux-thunk. It allows developers to dispatch a function that returns an Observable, Promise or iterable of action(s). When the observable emits an action, or the promise resolves an action, or the iterable gives an action out, that action is then dispatched as usual.
#### Development Purposes / debug
* redux-devtools (https://github.com/reduxjs/redux-devtools)
* Redux DevTools is a set of tools for your Redux development workflow.
* redux-logger (https://github.com/evgenyrodionov/redux-logger)
* redux-logger logs all actions that are being dispatched to the store.