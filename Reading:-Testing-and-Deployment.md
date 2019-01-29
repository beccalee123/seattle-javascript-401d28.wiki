## Types of Enzyme Rendering:
- Shallow rendering: useful for constraining yourself to testing a component as a unit to ensure you aren't indirectly asserting on behavior of child components
- Static rendering: used to render react components to static HTML. The resulting HTML structure is then analyzed
- Full rendering: full DOM rendering ideal for use cases when you have components that may interact with DOM APIs. Also useful if you need to test components wrapped in higher order components
  - Must be run in an environment that "looks like" a browser environment
  - Full rendering mounts the component in the DOM, so tests can affect each other if using the same DOM

## Jest Snapshot Testing
- Useful to ensure UI doesn't change unexpectedly
- A UI component would be rendered, then a snapshot would be taken, then it would be compared to a reference snapshot. If the snapshots don't match, the tests will fail.

## Snapshot Best Practices
- Treat snapshots as code - commit them and review them as part of your normal review process
- Keep snapshots focused, short, and therefore readable.
- Use pretty-format to make human readable
- Tests should be deterministic
- Use descriptive snapshot names