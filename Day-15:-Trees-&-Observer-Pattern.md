## Observer Pattern:
- Used when there is a one-to-many relationship between objects. If one is modified, its dependent objects are notified automatically
- Subject: maintains a list of observers
- Observers: provide an update to the interface
- Good to use when you have an event you want to be heard by multiple parties
- You observe state changes
- This is used a ton in React

## Swagger Doc Demo
- We should not add any custom routes to our v1 router. If we must do custom, we can create a custom router or model
- Once swagger file is in the docs file... we can do some stuff!
  - Check video for John's version. Should help with some updates
- `npm i swagger-ui-express`
- Add new docs route to the v1 file
  - `const swaggerDocs = require('../doc/swagger.json');`
  - `router.use('api/v1/doc', swaggerUI.serve, swaggerUI-setup(swaggerDocs));`
  - `const swaggerUI = require('swagger-ui-express');`

## JSDoc Demo
- After entering the command, enter a description at the top star for what it does
- Check JSDocs website for documenting a class
- `npm install -g jsdoc`
- enter `jsdoc **/*.js -d ./doc`. This needs to be run again any time you update your docs. Could consider adding a script tag to your package.json to do this
  - Before doing this, you would either need to `rm -rf node-modules` and then do an `npm i` after the command above
  - OR you can make a config file that ignores them (see docs)
- Will then need to add a static route to app.js `app.use('/doc'express.static('doc'));`
- In readme, add docs path
- We will do this on every lab going forward


