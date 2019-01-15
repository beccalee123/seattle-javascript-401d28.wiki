## Facade Pattern
- Structural design pattern
- Takes a complex system and gives is a simple interface
- We've done this a lot!
- It provides entry points to each level of software
- Used to solve poorly designed systems

## Breadth-First Searching
- will look at each level of the tree
- not done recursively
- Done with a queue
- Visit first node, push it.
```
while(queue.length){
  shift first thing into the queue
  queue up left and right
  keep going til done
```
- Big O is O(w) for space
- When searching by height, it would be O(h) for space
  - The w is for width, the h is for height. Easy enough!
- Time would be O(n) since it will be for as many items as exist in the tree
- Today we'll write breadth-first method
