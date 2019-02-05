## React Suspense
- Helps handle async operations in regards to CPU power and data fetching
- Allows you to defer rendering part of your application until a specific condition is met
- Loading icons when data is fetching can be a good solution, but can become complicated:
  - If both parent and child have component loading states
  - When you need a component to load only after some other components have been loaded

### `createFetcher`
- Key module that makes Suspense work
- Available on npm as `simple-cache-provider`
- In render() method, read a value from the cache
- If the value is already cached, the cache throws an error
- When the promise resolves, React continues from where it stopped

More info here: https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8

## Redux Thunk
- Actions in redux are dispatched synchronously, which is a problem if you need to communicate with an external API or perform side effects
- Redux allows middleware to sit between actions being dispatched and actions reaching reducers.
  - Redux Thunk helps with this!
- Redux thunk middleware lets you call action creators that return a function instead of an object. That function receives the dispatch method, which is used to dispatch regular, synchornous actions inside of the body of the function.
- Most common use-case is communicating asynchronously with an external API to retrieve or save data. 