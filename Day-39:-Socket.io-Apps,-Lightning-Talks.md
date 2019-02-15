## Login/Auth testing solution:
- https://codesandbox.io/s/qqzwkyx2n9

## React Suspense
- Current issues with Async: could render text before images load
- With suspense, you have a fallback component that renders if all the data isn't available
- Goals:
  - Adapt to user's devices and networks
  - Fast interactions feel instant
  - Slower interactions feel responsive
- It's a generic way for components to suspend rendering while they load asynchronously actions
- Basically, it can pre-load info that can be rendered as the user needs it (i.e. Abramov's demo where he has a movie page hidden behind the one he's rendering, so it always has one loaded and one ready to display). Dan's example uses eager loading and makes it way easier.
- Dan's conference talk: https://www.youtube.com/watch?v=6g3g0Q_XVb4

## Recommendation:
- Get an Atlassian account and practice using it. People use it EVERYWHERE
- Predict your big O after your algorithm and prove it with your code. Also, refer to is runtime complexity, rather than Big O
- Practice binary search trees!
- http://bigocheatsheet.com/
- https://www.packtpub.com/sites/default/files/downloads/4874OS_Appendix_Big_O_Cheat_Sheet.pdf

## Demo
- Started around 11?
- API Server:
  - Can do DB ops & CRUD
  - Will be deployed to Heroku
- Q Server:
  - Hears things and sends them back out. Zero logic
  - Will be deployed to Heroku
- React:
  - Shows stuff
  - Logger can be added to React
- Flow:
  - DB creates a thing and tells Q server > q server gets it and sends it > react shows that the thing was made
- global.Q makes Q globally available
- Best to not put Q work in API routes because all it's supposed to do is control stuff
- API server now brings in Q server as a library
- We'll be making a React app that does what logger does (except in our browser, not in the terminal)
- React demo starts around 11:45am
- 

## Lab
- Get API Server and Q Server working
- Chat app will be refactored for the weekend lab
- Get Q server working, get API server working, then deploy your own
- John will post demo code
- Server only needs publisher file

API Server:
- Needs publisher file from Q
- Index.js needs to require the publisher file
- Index.js needs to set that Global.Q = new publisher
- Models.js needs to have an on each CRUD op, publish event, to the q with payload
- .ENV needs Q_SERVER= in it
- Deploy to Heroku

Q Server:
- Deploy to Heroku
- In server.js or index.js:
- Makes a new queue called database or something similar (needs to match the event name in model.js server file)
- Monitor (CRUD)
- Can either use our own Q server or the solution code

React-App
- .ENV has REACT_APP_Q
- Will need to deploy to AWS at the end
- Need subscriber file
