# Socket.io and React

## Combining React with Socket.io for real-time goodness
* https://medium.com/dailyjs/combining-react-with-socket-io-for-real-time-goodness-d26168429a34

Your `server.js` file should look like this:

````
const io = require('socket.io')();

io.on('connection', (client) => {
  client.on('subscribeToTimer', (interval) => {
    console.log('client is subscribing to timer with interval ', interval);
    setInterval(() => {
      client.emit('timer', new Date());
    }, interval);
  });
});

const port = 8000;
io.listen(port);
console.log('listening on port ', port);
````

First thing you want to do now is wire up the client socket code that’ll communicate with the server side socket to start a timer, by emitting `subscribeToTimer` and consume the `timer` events emitted by the server.

To do this, create a file in the src folder called api.js. In the api.js file, you want to create a function that can be called to emit the subscribeToTimer event to the server and feed back the results of the timer event to the consuming code.

## Going real time with Socket.IO, Node.Js and React
* https://www.valentinog.com/blog/socket-io-node-js-react/ 

React does exactly what its name implies: it reacts to state changes. 