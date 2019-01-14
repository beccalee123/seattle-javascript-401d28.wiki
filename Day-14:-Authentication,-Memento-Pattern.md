## Memento Pattern
- aka "undo"
- Use-cases: text editor
- Saves what you've given at any given character. 
- Originator is the application
- The originator has state. It will essentially be what's on your screen.
- The states are stored as mementos
- Mementos are managed by the caretaker
- The caretaker manages mementos but cannot read them or change them
- The originator makes the mementos
- The memento can never be changed

## Code Review
- See video!
- Don't need models because it's an application, not an API
- Solution code will be posted

## Today's Lab
- We'll get starter code, but it'll have bugs in it
- We need to go through and figure out why it's not working
- Once it works, we need to draw pictures and include in the UML
  - UML is a lot like jsDocs, but drawn on the whiteboard
  - It shows how the functions connect between files
- Today we'll need a UML AND a data flow diagram

## Authentication & Authorization
Authentication:
- Who you are
- We'll be focusing here initially
Authorization:
- What you can do

Auth-server:
- Create an account/user
  - Will need to collect info from the user
    - Will use a post `app.post('/signup')`
    - Get good info
      - Require username 
      - Require password < we won't do any password checking today
      - Will have an optional email entry
  - Sign-in
    - Username & password will be sent in the header
    - Get username & password
    - Validate
      - Bcrypt it in a compare. It'll be a true false which will either return a token or an error
    - Return token
    - Sign in is a post method because of the return of the token. It's creating a session
    - Tokens aren't secure, so they shouldn't contain secure info
Password Storage:
- We will use hashing to store passwords, specifically bcrypt and some salt
- Never store them in plain text
- Bcrypt is the current standard.
- The salt is passed to Bcrypt, which uses its algorithm to create a secured password
- Bcrypt will do secret + hash + secret
- The encryption is one-way. That's a firm requirement
- The encryption is also repeatable, so when a user logs in it'll check against bcrypt
  - It might look different when you enter it again, but it'll match somehow kind of magically
- Send back a token > it'll be a JWT

## Demo
`npm i bcrypt cors dotenv express jest jsonwebtoken mongoose mongo mongodb-memory-server supertest jest morgan`
env file:
```
MONGODB_URI=mongodb://localhost:27017/store
PORT=3000
SECRET=changethisplease
```
index
```js
'use strict';
require('dotenv').config();

const mongoose = require('mongoose');
const option = {
  useNewUrlParser: true,
  useCreateIndex: true,
};

mongoose.connect(process.env.MONGODR_URI, options);
require('./src/app.js').start(process.env.PORT);
```
- we set it up this way so supergoose can work for testing. Otherwise we'd have to write this each time we wanted to test the server

src/app.js
```js
'use strict';

const express = require('express');
const cors = require('cors');
const morgan = require('morgan');

const errorHandler = require('./middleware/400.js');
const notFoundHanlder = require('./middleware/404.js');
const authRouter = require('./auth/router.js');

// Create server
const app = express();

// App level middleware
app.use(cors()); // we run this first as our first level of security
app.use(morgan('dev'));
app.use(express.json());
app.use(express.urlencoded({extended:true}));

//Routes
//app.use(authRouter);

// catchalls
app.use(notFoundHandler);
app.use(errorHandler);

module.exports = {
  server: app,
  start: (port) { =>
    app.listen(port, () => console.log('app up on', port));
  }
}
```
src/middleware/500
```js
'use strict';

module.exports = (err, req, res, next) => {
  console.log('__SERVER_ERROR__', err);
  let error = { error: err.message | err };
  res.status(500).json(error);
};
```
src/middleware/404
```js
'use strict';

module.exports = (req, res, next) => {
  let error = { error: 'Resource not found' | err };
  res.status(404).json(error);
};
```
src/auth/router.js
```js
'use strict';

const express = require('express');
const User = require('./user-model.js');
const auth = require('./middleware.js');

const authRouter = express.Router();

authRouter.post('/signup', (req, res, next) => {
  let user = new User(req.body);
  user.save()
    .then(account => {
      let token = account.generateToken();
      res.status(200).send(token);
    })
    .catch(next);
});

authRouter.post('/signin', auth, (req, res, next) => {
  res.status(200).send(req.token);
});

module.exports = authRouter;
```
/src/auth/user-model.js
```js
'use strict';

const mongoose = require('mongoose');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

const users = new mongoose.Schema({
  username: {type:String, required:true, unique:true},
  password: {type:String, required:true},
  email: {type:String},
  role: {type:String, required:true, default:'user', enum: ['admin', 'editor', 'user']},
});

users.pre('save', function(next) {
  bcrypt.hash(this.password, 10) // this 10 is how many times the secret is added on and hashed
    .then(hashedPassword => {
      this.password = hashedPassword;
      next();
    }
    .catch(console.error);
});

users.statics.authenticateBasic = function(auth) {
  let query = {username:auth.username};
  return this.findOne(query)
    .then(user => user && user.comparePassword(auth.password))
    .catch(console.error)
};

users.methods.comparePassword = function(password) {
  return bcrypt.compare(password, this.password)
    .then(valid => valid ? this : null);
};

users.methods.generateToken = function() {
  let toke = {
    id: this._id,
    role: this.role,
  };
  return jwt.sign(token, process.env.SECRET || 'foo');
};

module.exports = mongoose.model('users', users);
```
src/auth/middleware.js
```js
'use strict';

const User = require('./user-model');

module.exports = (req, res, next) => {
  try {
    let [authType, authString] = req.headers.authorization.split(/|s+\);
      switch(authType.toLowerCase()) {
        case 'basic':
          return _authBasic(authString);
        default:
          return _authError();
      }
  }
  catch(e){
    console.log(e);
  }

  function _authBasic(str){
    let base64Buffer = Buffer.from(str, 'base64'); //buffer
    let bufferString = base64Buffer.toString(); //string
    let [username, password] = bufferString.split(':'); // john='john'; mysecret='mysecret';
    let auth = {username, password}; // {username: 'john', password:'mysecret'}

    return User.authenticateBasic(auth){
      .then(user => _authenticate(user));
    }
  }

  function _authenticate(user) {
    if(user) {
      req.user = user;
      req.token = user.generateToken();
      next();
    }
    else {
      _authError();
    }
  }

  function _authError(){
    next('Invalid user ID/password');
  }

  console.log(req.headers.authorization);
};
```
- can test by making a fake user `echo '{json}' post :3000/signup`
- can test sign in with fake user `http post :3000/signin -a jon:johnny`
  - Should get back a token or invalid
