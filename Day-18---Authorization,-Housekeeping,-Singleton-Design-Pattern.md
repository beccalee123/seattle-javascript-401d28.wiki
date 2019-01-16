## Housekeeping
- Your main file has to be at the root of your repo
- You can check your routes on postman once heroku link is working
- Weekend lab will start tomorrow!!!!! No lab 19! John will do in class
- Can reference day20 midterm project prep folder in class repo for project info
- Slack John and tell him who we do or don't want to work with, and any project ideas

## Singleton Design Pattern
- Limit the number of instances of a particular object to one (a singleton), and allow global access to the instance
- Use when you want to reduce need for global variables
- You want to modularize code
- You want to protect the singleton instance from changes (whether intentional or unintentional)
- Should only we used when you need one
- Object literals are singleton patterns
- Immediately-invoked function expressions can be used to return a singleton object
- Computer has one file system, or one window manager
- jQuery accesses all the jQuery methods
- Some people consider the singleton pattern an anit-pattern. They can violate the single responsibility principle. OOP frowns on global variables
- Think about it before you do it!
- When you require a file in twice, node only requires it once. 

## JWT
- Made up of header, payload, and signature. These are separated by dots.
- Typically, we only care about the payload (this would be the token object we create)
- The signature is like the secret we pass along
- The payload is Base64 encoded. It's not especially secure. It's just a way to transfer data safely

## Demo Stuff
- To run the server to see if auth is working: `http post :3000/signing - a name:password`
- Once we use jwt.verify we'll either get back an object OR a catastrophic error
- Make sure errors aren't _too_ specific. That can open you up to be vulnerable to security issues/hackers
- To use token from command line... `http get :3000/testing "Authorization:Bearer yourtoken`

## How could we make the tokens more secure
- set an expiration on the token
- could set a rotating secret, or "token seed"
- One time use
  - Would need to invalidate after use
- Could set a cookie
- Token has IP or other stuff
- Session collection
- Key-based system that bypasses all of the above
  - If we go the key route, the key and the token should look exactly the same. We'll likely need to use session id

## Binary Tree demo
```
levelOrder(){
  let results = [];
  let nodeQueue = [];

  nodeQueue.push(this.root);

  while(nodeQueue.length){
    let current = nodeQueue.shift();
    results.push(current.value);
    if(current.left) nodeQueue.push(current.left);
    if(current.right) nodeQueue.push(current.right);
  }
  return results;
}
```
Better to retun an array than console.log things than to console.log()