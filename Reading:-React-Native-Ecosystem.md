## Getting Started with React Native
- Expo is the easiest way to start building a new RN application
- Install expo on your phone and connect to the same wireless network you're using on your computer. You can then use the expo app to get a link to your project to open on your phone
- It's not currently possible to include custom native modules beyond the RN APIs and components available in the Expo client app
- If you're integrating RN into an existing project, skip Expo CLI and go directly to setting up the native build environment.

## Learning the Basics
- RN is built like React, but uses native components instead of web components as building blocks
- To understand RN, you'll need to understand the basic React concepts, like JSX, components, state, and props
- Hello world example:
```js
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class HelloWorldApp extends Component {
  render() {
    return (
      <View style={{ flex: 1, justifyContent: "center", alignItems: "center" }}>
        <Text>Hello world!</Text>
      </View>
    );
  }
}
```
- RN ships with ES2015 support, so you can use ES6 stuff without worrying about compatibility

## Ejecting
- If you find yourself needed to add custom native modules to a React Native project, you'll need to eject.
- Here's a guide on how: https://docs.expo.io/versions/latest/expokit/eject/ 