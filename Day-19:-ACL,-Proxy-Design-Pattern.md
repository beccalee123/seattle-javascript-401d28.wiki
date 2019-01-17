- To check heroku deploy: fill db with some info using http pie with the heroku link, then should be able to test routes in postman.

## Proxy Design Pattern
- It's a structural design pattern
- A class functioning as an interface to something else
- A class representing functionality of another class
- A surrogate or placeholder for another object to control access to it
- Can add indirection or obscurity to support controlled access and protect content
- Provide an interface to increase performance of resource hungry objects
- Enhance privacy and allow anonymity of client or server
- Tech examples: incognito, VPN, firewalls

## ACL or RBAC
- We can make an account, log in with basic, do stuff via token, therefore, you can protect your routes, data, and system
- This isn't enough!
- Anyone with a login can perform dangerous activities. We don't want that. 
- Middleware lets you continue or stops you
- You need ACL in order to do RBAC
- RBAC is middleware like `auth('delete')`
- ACL could have controls like: public > can read, editor > can create, read, update, admin > can do everything
- Based on your role, you'll be given a certain number of capabilities
- Can build ACLs based on hierarchy. Could be something like `Admin:[...editor, delete]`
- Could create a roles modes with roles and capabilities, then virtually connect roles table with users table

## Demo
- Currying is a function that takes a parameter that returns a function (or a function that returns a function. The returned function is a curried function).
- mw is a function that takes words, that returns a function that uses those words (see example)
```
const mw = (words) => (req, res, next) => {
  req.words = words;
  next();
};
```
- Reminder: the model is used for business logic

## Lab
- As a stretch goal for our lab, we should clean up some of our code
- Will need to add some sort of create role route in order to populate the roles table
- Don't need to worry about the schema route listed in the lab
- We also don't need to worry about patch
- Check apps/api-server/docs folder in the class repo and update docs with the config file and package.json file. You no longer would run the ** command, but would run `npm run docs`
- Will need 2 repos and 2 herokus
- This API server will be the one we want to keep