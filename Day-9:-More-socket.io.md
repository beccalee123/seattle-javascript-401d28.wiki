## Single Responsibility Principle:
- Every module or class should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated by the class
- Cohesion: used to describe how relevant code segments within a class are to each other.
- Coupling: Similar to cohesion, coupling is used to describe how linked modules of an application are to each other
- Robustness: Used to describe how well a computer system or algorithm can handle malfunctions or mistakes in the codebase
- A class should only have one reason to change
- Basically shoots to have each function do just one thing

## Tips for lightning talks:
- Keep text minimal > people will read rather than listen
- Use images whenever possible to help people understand

## Code Review:
- **TODO: ADD VIDEO LINK**
- Broadcast.emit is used so everyone but you receives the event
- Emit on its own goes to everyone, including you.
- The server, the logger, and the app all operate on their own so we don't need to import the files. JUST the libraries we use.
- Can be used as a hub for activity.
- For example, with bookapp, the save function could be logged in logger. If the db changes and the cache needs to be cleared it needs to hear the event and rerun, etc. 
- 