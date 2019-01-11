## Observer Pattern:
- Used when there is a one-to-many relationship between objects. If one is modified, its dependent objects are notified automatically
- Subject: maintains a list of observers
- Observers: provide an update to the interface
- Good to use when you have an event you want to be heard by multiple parties
- You observe state changes
- This is used a ton in React

## Swagger Doc Demo
- We should not add any custom routes to our v1 router. If we must do custom, we can create a custom router or model
- Once swagger file is in the docs file... we can do some stuff!
  - Check video for John's version. Should help with some updates
- `npm i swagger-ui-express`
- Add new docs route to the v1 file
  - `const swaggerDocs = require('../doc/swagger.json');`
  - `router.use('api/v1/doc', swaggerUI.serve, swaggerUI-setup(swaggerDocs));`
  - `const swaggerUI = require('swagger-ui-express');`

## JSDoc Demo
- After entering the command, enter a description at the top star for what it does
- Check JSDocs website for documenting a class
- `npm install -g jsdoc`
- enter `jsdoc **/*.js -d ./doc`. This needs to be run again any time you update your docs. Could consider adding a script tag to your package.json to do this
  - Before doing this, you would either need to `rm -rf node-modules` and then do an `npm i` after the command above
  - OR you can make a config file that ignores them (see docs)
- Will then need to add a static route to app.js `app.use('/doc'express.static('doc'));`
- In readme, add docs path
- We will do this on every lab going forward

## Trees
### Vocab
- Everything in a tree is a node. A node is definitely a thing
- Edge: like a link or connection
  - in LL, always .next
  - In BT, left and right
- Root: It's the "top". Changes depending on where you're starting
- Leaf: no children. But children *can* be added, they're just no longer a leaf
- Height: max # of edges from root to leaf
- Depth: how deep is a particular node on the tree. Node to its root in edges
### Binary Tree
- If a tree is balanced, the max edges on the left/right are within one node of the other side (ie height of 4 edges on left, 5 edges on right)
- It's important to balance a tree
- Any node can become a root
- Any particular node can only have two edges
- This will always be O(h)
- If it's unbalanced, the h (height) is as big as n (the number of things)
- A complete tree is where every node before the last leaf has two children
  - Some algorithms require a complete tree to work. They're pretty advanced, tho
### Binary Search Tree
- First number becomes root
- If less than, goes to left, if greater than goes to right
- Trees typically don't have duplicates

## Trees Demo
Recursion example
```js
'use strict';
//normal way
function addTheRightWay(a,b){
  return a + b;
}

//recursion way > a function that calls itself
function addTheRidiculousWay(a,b){
  if(b === 0) {return a;}
 return addTheRidiculousWay(a+1,b-1);// basically this will call itself until b = 0
}

//this would be O(nLog(n))
```
- Recursion can create stack overflow. There could be no end. There could be an infinite loop
Tree Example:
nodes
```js

'use strict';

class Node {
  constructor(value){
    this.value = value;
    this.right = null;
    this.left = null;
  }
}

module.exports = Node;
```
trees
```js
'use strict';

const Node = require('Node filepath');

class Tree{
  constructor(){
    this.root = null;
  }
  preOrder(){ //vist when on it
    let nodes = [];
    let _walk = (node) => { //good practice to prefix with an underscore if you're creating an internal function
      nodes.push(node.value);
      if(node.left){_walk(node.left);}
      if(node.right){_walk(node.right);}
    };
    _walk(this.root);
    return nodes;
  }
  inOrder(){ //inspect as you leave it
    let nodes = [];
    let _walk = (node) => {
      if(node.left){_walk(node.left);}
      nodes.push(node.value);
      if(node.right){_walk(node.right);}
    };
    _walk(this.root);
    return nodes;
  }

  postOrder(){
    let nodes = [];
    let _walk = (node) => {
      if(node.left){_walk(node.left);}
      if(node.right){_walk(node.right);}
      nodes.push(node.value);
    };
    _walk(this.root);
    return nodes;
  }
}

module.exports = Tree;
```
Making a binary tree by hand
```js
'use strict'
//import node and tree

let tree = new Tree();
let a = new Node('a');
let b = new Node('b');
let c = new Node('c');
let d = new Node('d');
let e = new Node('e');
let f = new Node('f');
a.left = b;
a.right = c;
b.left = d;
b.right = e;
tree.root = a;

console.log(tree);
console.log(tree.preOder());
```
- As you traverse through the tree, you "visit" the nodes
- Good to run the debugger in your file to see how things are working
  - It'll help us understand the recursion

##Lab
- The UI and views should stay the same
- We'll modify the server code, which is provided and is ENORMOUS
- Convert SQL to mongo
- The started code *works* (thank god)
- PG and Mongo should be interchangable via something in the ENV file (this may be hard)
  - Recommends modularizing postgres to postgres models
- 