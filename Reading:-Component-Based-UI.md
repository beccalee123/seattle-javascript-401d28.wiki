## About JSX
- A syntax extension to JS that can be used with React to describe what the UI should look like
- JSX produces React elements

## Why use it?
- React embraces the fact that rendering logic is inherently coupled with other UI logic. Instead of separating technologies, it separates concerns into components.
- It helps React show more useful error and warning messages
- It prevents injection attacks!

## Rendering Elements
- An element describes what you want to see on screen
- Unlike DOM elements, React elements are plain objects and cheap to create. React DOM updates the DOM to match the React elements
- React elements are immutable. It represents the UI at a certain point in time
- React only updates what's necessary. It compares the element and its children to the previous one and only applies the necessary DOM updates
