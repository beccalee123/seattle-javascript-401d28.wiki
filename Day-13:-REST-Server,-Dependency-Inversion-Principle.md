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
