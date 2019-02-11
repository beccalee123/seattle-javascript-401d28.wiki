## Context
- Context provides a way to pass data through the component tree without having to pass props down manually at every level
- Context is designed to share data that can be considered "global" for a tree of React components, such as the current authenticated user, theme, or preferred language. 
- You can essentially use a provider to pass context to other elements (in the example, they showed a ThemeContext, with a value of "dark")
- Components in the middle don't have to have the theme passed down explicitly anymore
- Context is primarily used when data needs to be accessible to MANY components at different nesting levels.
- The big drawback is that it makes component reuse more difficult.

## Hooks 
- Let you use state and other React features without writing a class
- Hooks are functions that let you "hook into" React state and lifecycle features from function components.
- They don't work inside classes, they let you use React WITHOUT classes. 
- Some built-in hooks are provided (useState, for example)
- Only call hooks at the top level. Don't call them inside loops, conditions, or nested functions
- Only call hooks from React function components. Don't call them from regular JS functions.
