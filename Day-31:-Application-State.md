## State
### Component State:
- Any component can have state
- c1 can get state to c2 by having it live inside of c1
- It can have its own state or have c1 props passed in
- c2 CANNOT change the state of c1
- State can be sent to children only. State cannot be shared between siblings
- If there's a function in c1 that lets you change state, then c2 could provide the new state

### Redux
- What if we want all components to share state?
- Redux lets all components attach to state
- The component can pull state in
- The data is typically named (i.e. state.animals)
- Redux store contains two important things:
  - Data ("state")
  - Actions (functions, or ways to change state)
  - 
- Components can essentially reach up into the cloud and get whatever they want, rather than having to have it passed down by parents

## Demo
- bring in react-redux and redux
- reducers are activities we perform to change data. For example, if the user clicks a button, it triggers a function that triggers a reducer 
- Reducer ends up being a function

store > index.js
```js
import(createStore, combineReducers, applyMiddleware) from 'redux';
import peopleReducer from './person-reducer.js';

let reducers = combineReducers({
  person: peopleReducer
});

export default () => createStore(reducers);
```
store > person-reducer.js 
```js
let initialState = { name: "Sam Sample" };

export default(state = initialState, action) => {
  let {type, payload} = action;
  switch(type) {
    case 'CHANGE':
      return {...state, name: payload};
    case 'RESET':
      return initialState;
    default:
      return state;
  }
}
```
index.js
```js
import React from 'react';
import ReactDOM from 'react-dom';
import {Provider} from 'react-redux';
import App from './app.js';

import createStore from './store/'
const store = createStore();

function Main() {
  return(
    <Provider store = {store}>
      <App />
    </Provider>
  );
}

const rootElement = document.getElementById.('root');
ReactDOM.render(<Main/>, rootElement);
```
app.js
```js
import React from 'react';

import Name from './components/name.js';
import Changer from './components/changer.js';
import Person from './components/person.js';

class App extends React.Component {
  render() {
    //old way
    return <Name name="John">;
    
    // new way
    return(
      <>
        <Name/>
        <Person/>
        <Changer/>
      </>
    );

  }
}

export default App;
```
components > name.js
```js
import React from 'react';
import {connect} from 'react-redux';

class Name extends React.Component {
  constructor(props){
    super(props);
    this.state = {
      city: 'Seattle',
    };
  }
  render() {
    return(
      <>
        <h1>{this.props.cheese.name}</h1>
        <h2>{this.state.city}</h2>
    );
  }
}
const mapStateToProps = state => ({
  cheese: state.person,
});

export default connect(mapStateToProps)(Name);
```
changer.js
```js
import React from 'react';
import {connect} from 'react-redux';

import {changeName, resetName} from '../store/person-actions.js';

const Changer = (props) => {
  return(
    <section>
      <button onClick={() => props.handleChange('John')}>Change</button>
      <button onClick={() => props.handleReset()}>Reset</button>
    </section>
  );
};

const mapDispatchToProps = (dispatch, getState) => ({
  handleChange: (name) => dispatch(changeName(name)),
  handleReset: () => dispatch(resetName()),
});

export default connet(undefined, mapDispatchToProps)(Changer);
```
store > person.actions.js
```js
export const changeName = (payload) => {
  return{
    type: 'CHANGE',
    payload: payload,
  };
};

export const restName = () => {
  return{
    type: 'RESET',
  };
};
```
person.js
```js
import React from 'react';
import {connect} from 'react-redux';

class Name extends React.Component {
  render() {
    return(
      <>
        <h5>{this.props.person.name}</h5>
    );
  }
}
const mapStateToProps = state => ({
  person: state.person,
});

export default connect(mapStateToProps)(Person);
```

- the store file always looks the same, but you can add more stuff to it
- Actions can go into any file and make changes
- Almost none of the files require each other
- The name component doesn't bring stuff in, but wires everything up.
