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
- Scripting languages are run in an environment, which will, in turn, run machine code
- Typescript is not a scripting language. When it runs it transpiles into JS. It's a superset of JS
- Developed in 2012, supposed by modes editors and IDEs by 2014
- Thought to be a way of optimizing the language (this is a point of contention)
- Used to ensure that your large code bases have a layer of protection
- Helps avoid debugging
- Slower than JS because it has to compile to code

## Hooks (Side) Effects
- useEffect: do something after rendering
- No API required
- Already in function scope
- Runs after every render and every update
- An effect could be used, for example, to update the document title every time something is clicked
- Without useEffect, you would need to do componentDidMount and componentDidUpdate within a class.
- Effect hooks can also be used to reverse an effect. You can return a function with it!

## React Native deployment
- Go to developer.apple.com and make an account. Costs $99/year
- You need to create a secured certificate, a new app id, and a provisioning profile. All are required to upload to the app store
- Once you have a developer account, a lot of this can be done with expo using `expo build:ios`
  - it will prompt you for your apple id
- Once that's done, you can download an IPA file
- app.json is built-in, but you need to add an ios and android section
```
"ios": {
  "bundleIdentifier":"<app name>",
  "supportsTablet": <true or false>
}
"android": {
  "bundleIdentifier":"<app name>",
  "supportsTablet": <true or false>
}
```
- run `expo upload:ios`

In google:
- go to developer console
- Create project in APIs dashboard
- Go to API and select Google Play Android Developer
- Go to iam & admin and create a service account
- Then create key (choose JSON)
- Move the downloaded file into your repo at the root level
- go to play.google.com, login, and you'll get the dev portal
- hit API access, then click link on your product and link it to your account. Will need to provide an email address. Otherwise you can just use the default settings
- Hit create application, then enter a name
- Add info as needed
- Need a privacy policy to publish the app
- Need to upload the app in app releases. Open up an alpha track to create a release. Will upload apk file here
- In terminal `expo upload:android`
- Enter path to json file

- If your app was rejected, they'll give you solid reasons

## Lab
- We won't be deploying anything
- But we could consider deploying for our final project if we were making a mobile app

## Other
- Older lectures from the last class can be found here: https://www.youtube.com/playlist?list=PLVngfM2hsbi8YgcapLhdBF6NrNxkKRa6a