## What is Redux?
- a predictable state container for JS apps
- It helps you write applications that behave consistently

## Why use it?
- Takes away some of the complexity faced with state management
- Provides better dev experience
- Makes sure that testability isn't sacrificed

## Analogies
- A bank vault is to the bank what Redux Store is to Redux
- The state of your application is like the money you spend.
- Much like a vault keeps your money safe, the state of your application is kept safe by a store
- Much like you follow a process to withdraw your own money from the bank, you must also follow process to change/update the state of your app
- The cashier is to the bank what the reducer is to Redux

## Redux Principles
1. One applicate state object managed by one store
2. The only way to change the state is to emit an action, an object describing what happened. State is read-only. 
3. To specify how the state tree is transformed by actions, you write pure reducers