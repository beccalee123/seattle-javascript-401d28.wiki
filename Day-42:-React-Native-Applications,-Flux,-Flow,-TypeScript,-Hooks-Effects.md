## Flux
- Application architecture FB uses to build client-side web apps
- Compliments React's composable view components
- It's a pattern
- Tries to avoid using complex dependencies between modules with one-way data flow
- 3 Parts:
  - Dispatcher: used to broadcast payloads to registered callbacks
  - Stores: contain application state and logic
  - Views: listens for events that are broadcast by stores it depends on
- Action > Dispatcher > Store > View
- Pros: forces devs to be declaritive
- It's precursor to redux
- It doesn't have great documentation
- Redux uses flux > it basically made it a library so it would be easier to use
- Flux is still used in vue. It's cross-platform

## Flow
- Static type checker for JS
- Type checks limit technical debt and helps you scale with confidence
- Improves code read ability, early detection of errors, etc
- PropTypes are an example of basic runtime checks
- Flow gives more detail
- Pros: eslint plugins, great react support, easy integration and refactoring
- Cons: version changes, undocumented features, flow-result-checker
- Flow is used in a ton of code
- Fairly simple to integrate
- It won't likely break the app if something isn't working, but it will give you an ouput of where your errors are
- Likely has fallen out of favor due to just the trust that Microsoft has over something that has been created by a person. Flow may be easier to use, but may still fall our of favor because of this
- Basically Jest for types
- 

## TypeScript 
- Scripting languages are run in an environment, which will in turn run machine code
- Typescript is not a scripting language. When it runs it transpiles into JS. It's a superset of JS
- Developed in 2012, supposed by modes editors and IDEs by 2014
- Thought to be a way of optimizing the language (this is a point of contention)
- Used to ensure that your large code bases have a layer of protection
- Helps avoid debugging
- Slower than JS because it has to compile to code

## Hooks Effects