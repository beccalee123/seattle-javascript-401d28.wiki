## Types of Trees
1. Binary Trees
2. Binary Search Trees

## Common Terminology:
- Node: an individual item that makes up the data structure
- Root: the first/top node in a tree (unlike real trees, these are... upside down I guess)
- Left Child: the node to the left of the root
- Right Child: the node to the right of the root
- Edge: the link between two nodes
- Leaf: a node that doesn't contain either a left or right child
- Height: the number of edges from the root to the bottommost node

## Traversal:
- Depth first
  - traverses the depth (height) of the tree
  - different traversals determine at which point the root is looked at.
    - Preorder: root, left right
    - Inorder: left, root, right
    - Postorder: left, right, root
- Breadth first
  - Iterates through the tree by going through each level of the tree node by node
  - Traditionally leverages a queue to traverse the width (or breadth) of the tree

## Binary Search Trees
- A type of tree that has structure attached to it. 
- The tree is organized in such a manner where all values smaller than the root are place to the left, and all values greater than the root are placed to the right

## Searching a Binary Search Tree
- It's quick!
- You just come the node you're searching for against each root of the tree, and then determine which direction to traverse