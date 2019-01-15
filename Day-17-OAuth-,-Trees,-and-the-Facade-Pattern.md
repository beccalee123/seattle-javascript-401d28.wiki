## Facade Pattern
- Structural design pattern
- Takes a complex system and gives is a simple interface
- We've done this a lot!
- It provides entry points to each level of software
- Used to solve poorly designed systems

## Breadth-First Searching
- will look at each level of the tree
- not done recursively
- Done with a queue
- Visit first node, push it.
```
while(queue.length){
  shift first thing into the queue
  queue up left and right
  keep going til done
```
- Big O is O(w) for space
- When searching by height, it would be O(h) for space
  - The w is for width, the h is for height. Easy enough!
- Time would be O(n) since it will be for as many items as exist in the tree
- Today we'll write breadth-first method

## OAuth2
- Open authentication protocol
- Using someone else's login system as a facade over your own
- The two systems are linked together, but our side determines the linking
- When you log in with OAuth, you're logging in AND giving access
- The application you say yes to is now essentially you, in terms of the permissions it has
- Again: authentication is who, authorization is what.
  - OAuth is BOTH
Process:
- user/client > server > link > google > popup > yes > google > google sends code > server > server sends code > google token server > google token server sends token > server > server sends token and query > google+ service > token allows server to access services like it's you (token must be sent with every request) > google+ server sends back info > server processes info > server sends processed info > client/user
- This will be made up of a bunch of superagent calls