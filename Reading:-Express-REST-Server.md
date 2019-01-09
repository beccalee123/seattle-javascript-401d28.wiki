## What is Express Router
- Express Router is a mini express application without all the bells and whistles of an express application, just the routing stuff.

## What does Express Router do?
- It can be used multiple times to define groups of routes
- It can be applied to a section of a site
- Allows you to use route middleware to process requests
- Allows you to use route middleware to validate params
- Allows you to use `app.route()` as a shortcut to the router to define multiple requests on a route

## What is middleware
- Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. 

## What does middleware do?
- Middleware functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

## Order of calls
- The order in which middleware is executed is important in Express, given that the route matches also needs to be considered.
- the first function executes first, then the route handler and then the end function.