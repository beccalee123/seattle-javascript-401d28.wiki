## Lightning Talks
- Less presentation, more coding
- Slack out a link or a repl
- Will talk on React Hooks - State with Ryan

## Code Review
- Starts at 10:10am
- modal review at 10:22am
- Take the boilerplate and copy it (the vertical centering in particular)
- Code here: https://codesandbox.io/s/43x42nwmn7

## Weekend Lab
- Create the yaml file first with the env info. Then, kill that env file, and make a new one with the lab requirements which DOES need to push up to github
- JSDoc needs to be written but NOT deployed.
- The UML shows how the code touches. The data-flow shows how the user interacts
- We won't need to touch any of the backend or routes. That's just in there for info.

## Graphs
- Lecture started at 11am
- Graphs are common in interviews
- Graphs are made of vertices, and they are connected by edges. These are the only two rules!
- Once you have to define the graph and code it, you will need to create your own rules for what to allow and disallow
- Directed edges define a specific direction
- If edges are not directed, you can go whichever direction you want, so long as they're connected by an edge
- Most graphs will not be weighted in problems since they add complexity, but they're included FREQUENTLY IRL
- Self-loops are when something loops back to itself
- Self-loops make everything more complicated
- Cycles also make life more complicated! But we'll see these a lot, both in interviews and IRL
- Out-degree is the number of edges that go out from the node
- In-degree is the number of edges that go into the node
- In non-directed, the degree would just be the number connected to the node (ie, 1 in 2 out, would instead be 3 because there's no direction)
- Graphs are derived from the concept of diverting rivers and water sources into the optimal directions to keep crops watered year-round.
- Weight helps you find the most efficient route
- Nodes without connections are islands. They are part of the graph but NOT part of other structures
- Two main ways of implementing: adjacency matrix and adjacency lists
- Adjacency matrixes are 2D arrays. They're not used frequently. They're messy
  - Used most commonly when a graph is complete or connected
- Complete is when every vertex is connected to every other vertex
  - The traversal is as fast as possible, but they take up too much room
- Connected is when there are connections to all vertexes
- Adjacency lists combine hashmaps and linked lists
  - These are easier to code!
  - Typically you store the graphs this way, but if you need linear math you can transform it to an adjacency list

### How to search for values
- In graphs you will always be given two nodes:
  - The start
  - The end
    - There aren't necessarily specific starts and ends, just whatever is specified.
    - You will know for sure they're in the graph
- How do you find the most optimal paths?
- Breadth-first traversal
  - Finds the most optimal path if there are no weights
  - If there are weights, breadth-first search can't do it. You'd have to use Dijkstra's algorithm (priority queue) or A*(guessing how close to goal we are)
  - Uses queues!
  - You can use a priority queue and a guess? Guess is trying to guess how close we are to the goal

## Demo 
See video: starting around 11:40am
- Files here: https://github.com/codefellows/seattle-javascript-401d19/tree/master/51-extra-graphs/src
- No languages have graph classes. We have to create our own.
- A neighbor is any node that can be accessed with one step
- The BFS uses a set (like a hashmap with just keys) to store nodes that have been visited
  - This set helps us avoid infinite looping
  - 