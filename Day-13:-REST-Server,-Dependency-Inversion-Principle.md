## Dependency Inversion Principle
- Loosely coupled code, cohesive and truly encapsulating the real needs of the business appropriately
- Depend on abstraction, not concretions
- High-level modules should not depend on low-level modules. High-level modules should depend on abstraction
- Abstractions are smaller pieces of code that are relevant to the data you're working with. They cannot be modified, but they can extend the superclass
- Software should be broken down into smaller modules
- This plays off of open/close and Liskov

## Code Review/REST server lecture
- **TODO: ADD VIDEO LINK**
- Middleware runs in order specified, Express tries to match that
- `app.use(express.json())` is middleware that tries to server your request, but rendering the request to json
- If middleware *can* solve your request, it *will* (even if that thing isn't quite right).
- Call next only when you have a next thing to do
- But next can cause issues with headers! So it doesn't always make sense to use on GET routes
- Next is good tool for error handling though. *That's* why you would use it with a GET route
- app.use runs on every request
- The ERROR can't send headers after they are sent error often happens as a result of a next or a catch
- .end terminates the request

### Middleware:
  - Basically takes us through the train of events we need to get the info from client to server to browser. (sometimes it goes directly there)

### Routing:
- A router is specialized middleware that's set up to convert routes to modules
- npm i cors and morgan
- We'll want to look at stats about our website
- Morgan uses the Apache common log format. Every website uses this format to get website stats
- Morgan gives you the full common log format
- We'll use the dev version, which will have concise outputs relevant for devs
- Morgan gives us a better console log that helps us have solid, well-tested middleware
- CORS should be the first thing to bring in, then morgan, then express. Need cors for heroku to work
- Can break routes into functions rather than always running them as inline handlers

### Data Models
- The model will apply business rules to the data (a certain id format, etc.)
- Use uuid to create unique id numbers
- Schema object describes how you want data to look. In it, you'll describe what you want the object to look like. You could include type checking here, too.
- We'll write functions in this model that match RESTful verbs
- `(for let key in schema)` would work to traverse an object. You would use `of` instead to traverse an array
- 
