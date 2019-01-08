## Interface Segregation Principle
- Clients should not be forced to depend on methods it does not use. 
- Don't give child members methods they aren't going to use/shouldn't be using
- You don't want certain classes to do things they shouldn't be able to
- You could use a factory class in JS since we don't have interfaces available

## Code Review:
- We use versions in our API prefix so people subscribing can still access the info in the format they're using
- With APIs, you should always support the old versions
- Create a `routes.json` file where you can include your routes
- `json-server --watch <path to file you're watching> --routes --<path to routes file>`
- If you install json-server locally, your json-server will be added to your node modules and you can use it as a library to write commands.


server.js file
```javascript
'use strict';

const jsonServer = require('json-server');
const server = jsonServer.create();
const router = jsonServer.router('file path');
const middlewares = jsonServer.defaults();

//Custom Output

router.render = (req, res) => {
  res.jsonp({
    count: res.locals.data.length,
    results: res.locals.data,
  });
};

server.use(middlewares);
server.use(router);
server.listen(3000, () => console.log('Our server is up'));

```
- to run, would need to run nodemon from the folder it's in, and also run http and the file path.
### Swagger
- When swagger is working you should get an example of the output when you click on one of the buttons.
- Then, when you hit try it out with your server running, you can hit execute and then get the results. If that doesn't happen, something isn't working.
- Reference the video to see John's general setup
- **TODO: ADD VIDEO LINK FOR REVIEW**

### Class repo update
- There now an apps folder in the class repo that has the q server source code. 
- It will soon have our demo from today in it, too

## Express Flow
- Behind the scenes, express is basically an event handler system
- The Request object:
  - Body: usually the object posted to you.
  - Header: an object that contains the inbound instructions
  - Params: an object that contains something like `/foo/:id` (the id is the parameter)
  - Method: String
  - Query: object like `/foo?ID=1&name=J` (the actual query string)

**TODO: ADD LINK TO DEMO VIDEO**
- Middleware:
  - Every express route can take next and will run the next series in the thing
  - Express gives you req, res, and next
  - Middleware uses a gateway so you can't go any further. If the middleware encounters an error, it'll stop the whole process. If no errors, and the nexts would chain
  - A good use of middleware is to use it as a logger to log every request that happens
  - Middleware is often used for errors
  - We should start using req, res, and next in every route.
  - app.use essentially means "run this first before everything else"
  - the order that you list your app.use's specifies the order things should run

## Lab:
- Will need to get put and delete working
- May want to use UUID to assign an id to each item in the db
- Figure out a better way to handle db (an array is... not great).
- Modularize the code!
  - Probably wise to move the middleware out to another file
  - May error codes like 404, too?
- Write tests on our functions > see if the db runs correctly, etc.

## Testing servers
- Install the supertest package

## Design
- Can the content of a p tag and replace with a form (with all the correct sematic markup)
- 
