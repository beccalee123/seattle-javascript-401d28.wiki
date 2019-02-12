## Socket.io & React
- Combining React & Socket.io can help you create an app that responds to events from the server in real-time. The data will get pushed to the client from the server, instead of being pulled form the client.
- Good for lots of different applications: chat, games, trading, weather, etc.
- Websockets are long-running duplex channels between the client and the server
- The most important thing to do on the server is to handle the connection of a client so you can publish (emit) events to that client
- Since React reacts to state changes, it can store an emitted event inside of a component's state, and only render the text that's subject to change

Detailed demos available here: https://medium.com/dailyjs/combining-react-with-socket-io-for-real-time-goodness-d26168429a34
and here: https://www.valentinog.com/blog/socket-io-node-js-react/