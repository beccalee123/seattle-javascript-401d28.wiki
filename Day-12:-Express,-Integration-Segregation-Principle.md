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