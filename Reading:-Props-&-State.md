## setState
- The only legitimate way to update state after the initial state setup
- When a request to setState is triggered, React creates a new tree containing the reactive elements in the component, along with the updated state
- The tree is then used to figure out how the UI should change in response to the state change
- Major things to know:
  - Updates to a component state should be done using setState()
  - You can pass an object or function to setState()
  - To update state multiple times, it's good to pass a function
  - You should not depend on this.state immediately after calling setState. You should make use of the updater function instead.

## Functional vs Class Components
Functional component:
```js
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```
ES6 Class Component
```js
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
### Differences
- Syntax! A functional component is a plain JS function that accepts props as an arg and returns a React element, whereas a class component requires you extend from React.Component and create a render function to return a react element
- You can't use setState in a functional component! 
- You also can't use lifecycle hooks

## Why use a functional component
- They're easier to read and test
- You end up with less code
- They help with best practices. It's easier to separate container and presentational components
- There may be a perf boost