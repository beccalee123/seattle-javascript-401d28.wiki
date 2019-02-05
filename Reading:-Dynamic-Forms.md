## HTML Forms in React
- HTML form elements work differently in React. 
- The form data is usually handled by the component rather than the DOM
- The container component is responsible for storing its state
- The ref attribute contains a reference to the DOM, which is problematic since they offer a backdoor to the DOM

## Controlled Components
- the form data is handled by a React component
- React's component formate lets you create customer components for different parts of your form (like input) that can be reused to compose a FormContainer

## FormContainer
- A container component that renders all of the form elements and handles all business logic
- It takes care of updating the stat eof the form, handling submissions, making API calls, and dispatching Redux actions
- Dumb components are concerned with how the form looks and contain the actual DOM markup

## Details:
- for specific markup, see: https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y