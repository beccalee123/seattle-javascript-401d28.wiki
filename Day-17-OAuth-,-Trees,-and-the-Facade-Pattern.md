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
Process (this is specific to google, but others will have some differences):
- user/client **>** server **>** link **>** google **>** popup **>** yes **>** google **>** google sends code **>** server **>** server sends code **>** google token server **>** google token server sends token **>** server **>** server sends token and query **>** google+ service **>** token allows server to access services like it's you (token must be sent with every request) **>** google+ server sends back info **>** server processes info **>** server sends processed info **>** client/user
- This will be made up of a bunch of superagent calls
### Today:
- We have an auth server that does basic auth (username and password gives you a token)
- The next level to that is OAuth (remote gives you a token)
- Tomorrow we'll do Bearer Auth (token)
- www server
  - John will demo one specific to google
  - We will write one for another service, like github
  - Creates a link to a popup or login form
    - This part is NOT standardized
- Auth server router will have a GET route called OAuth
  - When the person says yes, google will call this route and give us a code
  - We will then call a function that handles all the handshakes
  - We will end with an object 
  - The object will go to our model and add the user
  - We will send back the token
  - Tomorrow we'll use the token to log in using Bearer

## Demo
- Google+ api lets us access account. We don't need to use it as a service
- Once client id & secret are created, they should be added to the env file
- We'll need to follow whatever process our assigned provided has
- findOne in mongo always returns null or something, so we need to manually throw an error if it returns null

## Lab:
- Deploy to heroku if we can
- Will turn in one repo, one readme, one report. Can all work together.
- 4 hours for API, then write report
- We will present tomorrow

Work with Jon for code challenge, work with Caity and Lena for Wordpress API