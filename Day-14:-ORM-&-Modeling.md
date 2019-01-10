## Joining tables in Mongo
- Recap: documents are queries, tables are collections
- CODE REVIEW: Add video link!
- Need to bring players schema into teams schema & give configs
- Lifecycle hooks allow you to affect how mongo works throughout the process
- Mongo is typically not great for joining a ton of data, but it can be used strategically like in the example below
```js
'use strict';

const players = require('./players-schema.js');
const mongoose = require('mongoose');

const teams = mongoose.Schema({
  name: {type:String, required:true},
}, {toObjext:{virtuals:true}, toJSON:{virtuals:true}});

team.virtuals('players', { //this basically gives multiple collections a virtual connection
  ref: 'players',
  localField: 'name', //the field in this schema
  foreignField: 'team', //what it's called in the other schema
  justOne: false.
});

teams.pre('find', function(){ //this will run before the find
  try {
    this.populate('players');
  }
  catch(e){console.log('Find Error', e)};
});

module.exports = mongoose.model('teams', teams);
```
- You can't set up this linking both ways or it will end up in a circular loop!
- Maybe not make sense to use Mongo for scale, but it can be super helpful
- You can use lifecycle hooks in mongo (pre-find, find, post-find)
  - Mongoose calls them middleware

## DRYing our code
- Watch the video, tbh.
- When you throw an error in Express, your error will pick up the message and return it

## Heroku deploy with Mongo
- add `"start node index.js" to your scripts in package.json
- `heroku create`
- Go to dashboard and hit resources
- Enter mongo, and chose mLab
- Use sandbox free version and hit provision
- Under settings and config variables, you'll have mongo stuff auto added
- `git push heroku master`
- launch! Go to you path in the URL to see if things are working > `...herokuapp.com/api/v1/teams`, for example
- 
