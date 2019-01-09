## Dependency Inversion Principle
- Loosely coupled code, cohesive and truly encapsulating the real needs of the business appropriately
- Depend on abstraction, not concretions
- High-level modules should not depend on low-level modules. High-level modules should depend on abstraction
- Abstractions are smaller pieces of code that are relevant to the data you're working with. They cannot be modified, but they can extend the superclass
- Software should be broken down into smaller modules
- This plays off of open/close and Liskov

## Code Review/REST server lecture
- **TODO: ADD VIDEO LINK**
- Middleware runs in order specified, Express tries to match that
- `app.use(express.json())` is middleware that tries to server your request, but rendering the request to json
- If middleware *can* solve your request, it *will* (even if that thing isn't quite right).
- Call next only when you have a next thing to do
- But next can cause issues with headers! So it doesn't always make sense to use on GET routes
- Next is good tool for error handling though. *That's* why you would use it with a GET route
- app.use runs on every request
- The ERROR can't send headers after they are sent error often happens as a result of a next or a catch
- .end terminates the request

### Middleware:
  - Basically takes us through the train of events we need to get the info from client to server to browser. (sometimes it goes directly there)

### Routing:
- A router is specialized middleware that's set up to convert routes to modules
- npm i cors and morgan
- We'll want to look at stats about our website
- Morgan uses the Apache common log format. Every website uses this format to get website stats
- Morgan gives you the full common log format
- We'll use the dev version, which will have concise outputs relevant for devs
- Morgan gives us a better console log that helps us have solid, well-tested middleware
- CORS should be the first thing to bring in, then morgan, then express. Need cors for heroku to work
- Can break routes into functions rather than always running them as inline handlers

### Data Models
- The model will apply business rules to the data (a certain id format, etc.)
- Use uuid to create unique id numbers
- Schema object describes how you want data to look. In it, you'll describe what you want the object to look like. You could include type checking here, too.
- We'll write functions in this model that match RESTful verbs
- `(for let key in schema)` would work to traverse an object. You would use `of` instead to traverse an array

## MongoDB
- Mongo is a noSQL db
- Mongo runs JS-like syntax in its console
- Really good for document storers
- It's not a record storer
- As a result, Mongo is bad at joins. Everything belongs together!
- You essentially model out the fields you want. You can then merge multiple documents
- Great ease of use for humans
- data will be stored somewhere like `mongod --dbpath=/path/to/some/folder`
- to start mongo, just enter `mongo`
- To get list of dbs, enter `show dbs`
- To use a specific db, enter `use dbname`
- To see what's in that db, enter `show collections`
- To look at a data collection, enter, for example, `db.players.find();`
- To look at it in a nicer format, just tack on `.pretty()` after `.find()`
- To find something... `db.players.find({name:"Ben"})`

## Mongo Demo
- This needs to take in the same info as the teams db John demo'd
- `npm i mongo mongoose`
- Mongoose is the lib we use to talk to mongo dbs
- Enum or enumerator tells you valid values
- Mongoose is sort of the wild west of DBs without mongoose! Mongoose asserts rules.
```javascript
'use strict';

const playersModel = require('filepath to players schema');

class Players {
  constructor() {
  }

//these all return promises, so need to handle on the server file. See video.
  get(id){
    //.find({_id:ahufehuife}) find one
    //.find({}) find all
    let queryObjext = id ? {_id:id} : {};
    return playersModel.find(queryObject); //will give one or all
  }

  post(record){
    let newRecord = new playersModel(record);
    return newRecord.save();
  }

  put(id, entry){
  }

  delete(id){
  }
}

module.exports = Players;
```
players.schema.js
```javascript
'use strict';

const mongoose = require('mongoose');

const players = mongoose.Schema({
  name: {type:String, required:true},
  position: {type:String, required:true, uppercase:true, enum:['P', 'C', '1B', '2B', 'SS']},
  throws: {type:String, required:true, uppercase:true, enum:['R', 'L']},
  bats: {type:String, required:true, uppercase:true, enum:['R', 'L']},
  team: {type:String, required:true},
});

module.exports = mongoose.model(players???);

```
- Make an ENV file and set to... 
```
const MONGO = 'mongodb://localhost:27017/baseball';
mongoose.connect(MONGO);

server.start(3000);
```
## Lab
- Do this as TDD. Write tests on models before you start building the server
- buld models with tests!
- When you add them to server, the server is already wired to use them
- 