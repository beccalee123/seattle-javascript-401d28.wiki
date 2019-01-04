## Housekeeping
- Front row will start being our go-to video capture system. Youtube will eventually be phased out
- Good idea to add our lightning talks to our resumes- yes, even the ones from class!
- Shredfellows.ccs.net is a great resource for practicing code challenges

## SOLID principle: Open/Closed
- Software should be open for extension and closed for modification
- Easy to extend without needed to refactor legacy code
- A well-written class shouldn't have to be updated in multiple spots
- You will want to keep your code closed, you can extend it, but won't want to open up the code in order
- We've done this with the commands in our chat app
- Also with our classes lab
- We use a lot of these patterns in our coding without calling them out

## Warmup 4 Demo

Promises version
```javascript
'use strict';

const superagent = require('superagent');

let fetchPeopleWithPromises = () => {
  return superagent.get('http://swapi.co/api/people');
  .then(response => {
      let wholeThing = response.body; //Don't *need* this, but it will help us use debugger
      return response.body.results.map(person => {
        return superagent.get(person.url);
      });
  })
  .then(peoplePromises => {
    let foo = true; //another break point. Should see an array of requests at this point. They're promises.
    return Promise.all(peoplePromises)
      .then(people => {
        let foo = true; //another break point. Should see an array in of the objects for each individual person
        let names = [];
        for(let data of people){
          names.push(data.body.name);
        }
        return names;
      })
  })
  .catch(console.error);
};

fetchPeopleWithPromises()
  .then(people => console.log('Promise', people));

```
Async & Await version
```javascript
'use strict';

const superagent = require('superagent');

try{
  let fetchPeopleWithAsync = async () => {
    let peopleSet = await superagent.get('https://swapi.co/api/people');
    let people = (peopleSet.body && peopleSet.body.results) || []; // people will be either body & results, or an empty array in case we don't get results.
    let peopleRequests = people.map((person) => {
      return superagent.get(person.url);
    });
    let swapiNames = await Promise.all(peopleRequests)
      .then(people => {
        let names = [];
        for(let data of people) {
          names.push(data.body.name);
        }
        return names
      });
    return swapiNames;
  }catch(error) {console.error('There was a problem', error);}
};

fetchPeopleWithAsync()
  .then(names => console.log('Async', names);
```
- We can use the code editor debugger to inspect what we're receiving by adding a breakpoint
- We can do our warmups AFTER lab. Don't need to squeeze them in before. They're practice.
