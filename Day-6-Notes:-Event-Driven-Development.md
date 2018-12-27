## To-do
- [ ] update image links in arrays READMEs


## Lightning Talks
Work on lightning talk! Assignment here: https://canvas.instructure.com/courses/1488067/assignments/10337823
- John will share examples in the assignment
- These should be 10-15 minutes each

## Warm Ups & Design Challenges
- We start these this week!
- At the beginning, we'll take 45 minutes to 1.5 hours on these initially
- But they'll be the same every week so we'll get much much faster!
- Design challenges are due before the next class
- Suggested workflow: warmup, code challenge, design challenge(split this up- no need to do all in one go), lab.
- A lot of our labs this week will be refactoring
- Weekend labs will always be paired and should take about 8 hours

## Event Driven Development
### What we've done so far:
- 201: Document.getElementById('foo').addEventListener('click', function(e){});
- 301: $('span').on('click', function(e){});
- 301: app.get('/content, (req, res) => {});
### Event Driven Programming
- Can be messy and nonlinear. It just kinda sits there not doing much.
- Modularizing code can be helpful, and writing functions separate from event listeners helps clean up your code and make it easier to follow (listeners at top, then functions).
  - May make sense to do a file for all the things you want to do and one that does them
  - Could also make sense to put spans all in one folder and as in another.
  - The modularization is essentially dealer's choice. There isn't a correct way (unless your company wants a specific way)
- Caches are largely event-driven

### Event Demo
Node Event Docs: https://nodejs.org/api/events.html
- Today we'll look at emitters and on.
```
'use strict';

const EE = require('events); //EE short for Event Emitter

const events = new EE();

console.log('In the app');

events.on('wake-up', wakeMeUp); //respond with an event
event.emit('wake-up', {time: '6am'}); //emit is basically triggering an event. The payload ({time:}) can be ANYTHING. It just lets you know the thing happened.

function wakeMeUp(payload){ // payload is data that neither party cares about. It's moving data from point a to point b
  console.log('I am awake');
  console.log({payload});
}
// the above would trigger the following in the console: 
// In the app
// I am awake
// {payload: {time: '6am'}}

```
- Emitting events and hearing events are the basic tenets of event-driven development 
- Emitters pretty much just scream over the mountain tops, "do the thing!"

### Modularized event demo
file 1: app.js
```
'use strict';

const events = require('./events.js');
const logger = require('./logger.js');
const cache = require(./cache.js');

events.emit('saved', {id:77});
```
file 2: logger.js < this file's job is to log stuff!
```
'use strict';

const events = require('./events.js');

events.on('saved', log);
events.on('deleted', log);

function wakeMeUp(payload) {
  let time = new Date();
  console.log({time, payload});
}
```
file 3: event.js
```
'use strict';

const EE = require('events');

const events = new EE();

module.exports = events;
```
file 4: cache.js
```
'use strict';

const events = require('./events.js');

events.on('saved', wakeMeUp);

function handleSave(payload) {
  console.log('Record ${payload.id} was saved');
  events.emit('updated', payload);
}
```