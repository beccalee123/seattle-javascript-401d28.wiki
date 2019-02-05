## Code Review
- Best thing to do is to look at examples, trust that things work, and then dig into why
- Actions are always dispatched. They have a payload and a type
- Reducer will then take that info and give back the new state
- The reducer is the thing that knows how to manage state
- Reducers essentially subscribe to the store
- Actions dispatch events by name, so anything with CHANGE will change.
- Actions/reducers must care about the same payload to work correctly
- Code review video starts at 9:52am
- The connect function makes the store work?

## Dynamic Forms
- The internet is basically a series of need and have
- Forms are the number one way someone can ask for information on the internet
- Redux form and JSONschema form are both widely used (the latter requires less wiring). \
- We'll be using the jsonschema form in lab today.

** Once we find what works for us, good to create our own boilerplate for React and Redux **

## Demo
- Redux forms starts around 11:15am
- React json schema form demo starts around 12:30pm


Create a schema.json file
```js
import React from 'react';
import JsonSchemaForm from 'react-jsonschema-form';

import schema from './schema.json';

const uiSchema = {
  _id: {'ui:widget': 'hidden'},
  __v: {'ui:widget': 'hidden'}
}

const Form = (props) => {
  const _handSubmit = data => {
    props.onSubmit(data.formData);
  }
  return(
    <JsonSchemaForm
      schema = {schema}
      uiSchema = {uiSchema}
      onSubmit = {props.onSubmit}
    />
  )
}
export default Form;
```
- this brings in the library, brings in the schema, brings in UI schema to hide fields, then render using library

## Lab
- Can use array index in place of id for now
- Use the provided server
- Recommend that we do the UML first