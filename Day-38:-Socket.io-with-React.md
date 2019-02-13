## Code Review
- May make sense to move capabilities out of cms and into individual files so the components only render when the condition has been met
- Prop-types can be used to help ensure your naming is correct.
- See video around 9:35am for demo
- Would be good to start using prop-types for a more robust codebase
- Would need to mount the component, wrap it in context, then make assertions within that block. Basically, tests need to be wired up the same way as your assertions
- The most important part is that context is being passed down properly
- To fix broken tests, need to bring in context and wrap records in context within the provider store
- See 9:57am for info on mock testing
- John will share testing files later

## Demo
- Starts around 10:40am
- Will need to bring in socket.io-client
- The rest of demo starts at 11:45am

