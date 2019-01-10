## Mongoose Sub Docs
- Subdocuments are documents embedded in other documents.
- You can nest schemas in other schemas!
- Mongoose has two distinct notions of subdocuments: 
  - arrays of subdocuments
  - single nested subdocuments
- Subdocuments are similar to normal documents. Nested schemas can have middleware, custom validation logic, virtuals, and any other feature top-level schemas can use. The major difference is that subdocuments are not saved individually, they are saved whenever their top-level parent document is saved.

## Mongoose Populate
- Population is the process of automatically replacing the specified paths in the document with document(s) from other collection(s). We may populate a single document, multiple documents, plain object, multiple plain objects, or all objects returned from a query.

## Mongoose Middleware
- Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions. 
- Middleware is specified on the schema level and is useful for writing plugins.
- Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.