## Code Review
### Conditionals
- Starts at 9:25am
- When condition is when it's true, show the stuff
- Unless condition is unless something is true, show the stuff (ie, only show stuff when the condition is false)
- If then else is basically if the condition is true, do this, else, do this. It's more of a series of events
  - Then is basically used to be syntactically clear on what is happening. That's it.
- NOTE: don't need to worry about propTypes in the video code
- Solution code: https://codesandbox.io/s/r4w1z412k4

### Cards and Decks
- Video starts at 10:54am
- With React needs to know about anything with state to be able to map to the DOM. If you're mapping over things and creating things into existence, it needs to know the id so that when you change data it'll update. Otherwise, it wouldn't be able to track changes

## Whiteboard solution
- Video starts at 11:28am
- See also... https://repl.it/@johncokos/array-subs
- Can fork the above and try returning an array. This will help clarify how it works

## Modals:
- Solution code: https://codesandbox.io/s/p5x007ykxm

## Lab:
- We DON'T need to code out the page where you enter the server site. JUST the pages where you enter the city and the page that renders results
- Convert templates into components
- Will want to reference the superagent SWAPI demo and the decks & cards demo
- Must work locally on this lab (cannot work on sandbox)
- Need to install create-react-app (`npm i -g create-react-app`)
- In folder you want to work in, enter `create-react-app city-explorer` to creat the react app
- You'll get a list of commands you can use. DON'T use `npm run eject` for now
- When we deploy, we'll use the AWS. Find the @johnfellows package on aws to find all the info (including ENV file requirements). Backup plan (only if this doesn't work) is to use S3 buckets
- Must keep styling and must use corresponding markup