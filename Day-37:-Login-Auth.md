## Testing
- See demo from around 9:20am
- John will send us solution code for the CMS so we can checkout testing.
- Link here: https://codesandbox.io/s/qkl37kjvlj

## Code Review
- When can name imports whatever you want, but they'll come in as whatever you exported as default
- To bring in the actual context, you need to bring it in by name and put it in curly braces
- Also need to export it with the React.createContext() bit
- Ideally should make increment and decrement buttons into their own components
- See video for polarity & code drying

## Login Auth
- A component could be if logged in, show logout link, else, show a form
- Auth div would render conditionally based on whether or not you're logged in, and whether or not you have the permissions/capabilities
- This will be a powerful set of tools!

## Demo
- Starts at 10:40
- app.js won't have state
- app.js needs to pull in Auth component, login component, and login context
- Wrap app in <LoginContextProvider>

auth.js
```js
import React from 'react';
import jwt from 'jsonwebtoken';
import {LoginContext} from './context.js';

//bring in if component for actual lab, but for demo...
const When = props => {
  return !!props.condition ? props.children : null;
}

class Auth extends React.Component {
  render(){
    return(
      <LoginContext.Consumer>
        {
          context => {
            let user = context.token ? jwt.verify(context.token, 'changeit') : {}; 
            let okToRender = 
              context.loggedIn && 
              (this.props.capability ? user.capabilities.includes(this.props.capability) : true );
            return <When condition = {okToRender}>{this.props.children}</When>
          }
        }
      </LoginContext.Consumer>

    )
    
  }
}

export default Auth;
```

login.js
```js
import React from 'react';
import superagent from 'superagent';
import querystring from 'querystring';
import {LoginContext} from './context.js';

const API = 'https://javascript-401-api.herokuapp.com';

//bring in if component for actual lab, but for demo...
const When = props => {
  return !!props.condition ? props.children : null;
}

class Login extends React.Component {
  
  handleSubmit = (e, loginMethod) => {
    e.preventDefault();
    superagent.post(`${API}/signin`).auth(this.state.username, this.state.password)
      .then( response => {
        let token = response.text;
        loginMethod(token);
      })
      .catch(console.error);
  };

  handleChange = e => {
    this.setState({[e.target.name]: e.target.value})
  }
  
  render(){
    return (
      <LoginContext.Consumer>
        context => {
          console.log(context);
          return (
            <>
            <When condition = {context.loggedIn}>
              <button onClick={context.logout}>Log Out</button>
            </When>
            <When condition = {!context.loggedIn}>
              <form onSubmit={(e) => this.handleSubmit(e, context.login)}>
                <input placeholder="username" name="username" onChange={this.handleChange}/>
                <input placeholder="password" name="password" onChange={this.handleChange}/>
                <button type="submit">Submit</button>
              </form>
            </When>
            </>
          )
        }
      </LoginContext.Consumer>
    );
  }
}

export default Login;
```

context.js

```js
import React from 'react';
import cookie from 'react-cookies';

export const LoginContext = React.createContext();

class LoginContextProvider extends React.Component {
  constructor(props){
    super(props);
    let token = cookie.load('auth') || null;
    this.state = {
      token: token,
      loggedIn = !!token,
      login: this.login,
      logout: this.logout,
    };
  }


  login = (token) => {
    cookie.save('auth', token);
    this.setState({loggedIn: true, token});
  }

  logout = () => {
    cookie.remove('auth');
    this.setState({loggedIn: false});
  }
  render(){
    return (
      <LoginContext.Provider value = {this.state}>
        {this.props.children} 
      </LoginContext.Provider>
    );
  }
}

export default LoginContextProvider;
```
- A cookie is a way for a dev to put info into your browser they can refer to later.
- Very much like local storage. Can be stored indefinitely as we please, tho
- Use provides permission to store cookies
- Tokens are great to store as cookies
- Tokens store id, user type, and capabilities
- Cookies are just KVPs
- Go to XHR in network in the console to look at your server calls. You can then pull the token and go to jwt to see the userid and capabilities
- In the applications tab, there's now a thing called auth that has the token in it
- This code is basically a starter. You'll need to adjust for whichever server you're working with.
- See demo for auth wrapping of components so they render when permissions are appropriate

## Lab
- Take the existing CMS (use our own or John's), and apply auth rules to it.
- Might need to add another span for style={edit}, or something like that
