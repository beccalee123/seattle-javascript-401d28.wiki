## Memento Pattern
- aka "undo"
- Use-cases: text editor
- Saves what you've given at any given character. 
- Originator is the application
- The originator has state. It will essentially be what's on your screen.
- The states are stored as mementos
- Mementos are managed by the caretaker
- The caretaker manages mementos but cannot read them or change them
- The originator makes the mementos
- The memento can never be changed

## Code Review
- See video!
- Don't need models because it's an application, not an API

## 
