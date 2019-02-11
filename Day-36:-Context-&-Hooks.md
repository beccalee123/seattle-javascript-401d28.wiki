## Context API
- Another way to manage state
- We're used to context in terms of "this"
- Component State is nested
- Redux uses store. Any component can link up to the store and get a value or run a function. Once you map state to props, you can use everything
- Context is also application state
- It's also a cloud that contains state and functions
- It also allows components to grab context if it needs/wants it
- Context is much more hands-on than redux
- Any component can elect to be a consumer of what's provided to them
- Context applies to anything surrounded by it
## Demo
content.js
```js
import React from 'react';
import {SettingsContext} from '../settings/context.js'

export default (props) => {
  return (
    <SettingsContext.Consumer>
      {
        (context) => {
          console.log(context);
          const styles = {context}
          return (
            <div>
              <h1>{context.title}</h1>
              <button onClick={() => context.changeTitleTo('John\'s Website');}>Change Title</button>
            </div>
          );
        }
      }
      <h1> Hello World </h1>
    </SettingsContext.Consumer>
  );
}
```
context.js
```js
import React from 'react';

export const SettingsContext = React.createContext();

class SettingsProvider extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      title: 'My amazing website',
      color: yellow,
      changeTitleTo: this.changeTitleTo
    }
  }
  
  changeTitleTo = title => {
    this.setState({title});
  }
  render() {
    return(
      <SettingsContext.Provider value={this.state}>
        {this.props.children}
      </SettingsContext.Provider>
    );
  }
}

export default SettingsProvider
```
- then would import SettingsContext into app file and wrap components in the return statement with <SettingsContext></SettingsContext>
- Any components nested in SettingsContext in the render will be seen as children
- Technically, you COULD use both context and redux, but it would be poor form. The exception would be using something like reduxForms. You could have that do its own redux thing and then you could do the rest of your work with context. Basically, 3rd party libraries are the exception to the rule.

## Lab
- We'll make a brand new app today
- Increment or decrement will change the global state that counter is showing
- We'll use context!
- We'll also use css in js
- See video for design challenge (if you choose to accept it)
