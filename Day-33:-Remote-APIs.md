## Housekeeping
- Weekend lab will be assigned tomorrow. We will work on it solo (unless we want to work with groups, which is fine)

## Code Review
- Starts at 10:45am
- Genericize Players to Record. Genericize initial state. 
- To deal with JSX comments, can make sense to pull your code out of the render and comment it out there
- Ends 11:48
- Code: https://codesandbox.io/s/mmqmrw3r1y

## Async Demo
- We should use composeWithDevTools for every redux app (install it in Chrome!)
- Redux starter code/demo: https://codesandbox.io/s/o4lqlnjk16
- When we need to fetch data, that initial request goes into actions, NOT reducer
- Thunk intercepts the action, tells it to run a function if needed, and THEN returns data
- Example of what thunk does:
```js
export default store => next = action =>
  typeof actions === "function"
  ? action(store.dispatch, store.getState)
  : next(action);
```
- Will need to bring in `redux-thunk` if it's not already included
- Reminder: you have to provide a key to anything you're looping over in React

