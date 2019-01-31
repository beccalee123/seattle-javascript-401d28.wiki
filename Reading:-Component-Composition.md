## The component lifecycle
- The component lifecyle starts with mounting, moves to updating, and stays there until it's removed from the virtual DOM. Then it's unmounted and removed from the DOM.
- The lifecycle methods allow us to run code at specific points in the component's life or in response to changes
### Mounting Methods
- Constructor initializes component state
- Component runs getDerivedStateFromProps (limited use)
- Render returns JSX
- React "mounts" onto the DOM
- componentDidMount method runs. Handle async calls to dbs and directly manipulate the DOM here.
- The component has now been created
### Updating Methods
- Triggered every time state or props change
- getDerivedStateFromProps is called
- shouldComponentUpdate is run. This let's you compare old props/state with new props/state and determine if your component should re-render. If it returns false, the update cycle ends
- getSnapshotBeforeUpdate runs if the above is true, and React re-renders
- Then runs componentDidUpdate
### Unmounting Methods
- Last stage of component lifecycle
- componentWillUnmount right before you remove a component from the DOM
- Use it to clean up open connections like sockets
### Other Methods
- forceUpdate, which causes a re-render. Avoid it.
- getDerivedStateFromError runs in the event of an error. You can update state to reflect that it occurred. Use frequently.

## Higher-order components
- A function that takes a component and returns a new component
- Allow us to abstract shared logic between components into a single overarching component
- Good for auth

## State and setState()
- When there's a state change, React will trigger a re-render a component
- State is changed via the setState method, by taking an object and merging it into the current state
- setState is async, so state won't always update immediately after you call it. This can be avoided by passing a function instead of an object

## React Context API
- Global state for components
- Allows you to create global context objects that can be given to any component you make. 
