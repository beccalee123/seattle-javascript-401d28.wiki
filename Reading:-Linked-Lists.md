# About Linked Lists

## What is a linked list?
A linked list is a sequence of nodes that are connected to each other. The defining feature is that each node references the next one in the link. 

## Linked list structure
A link list is made up of a series of nodes, which are elements of the list. They have a starting point that references the first node, which is referred to as the head. The end of the list is a node that points to null.

## Data structure type
Linked lists are linear data structures, which means that there is a sequence and an order to how they are constructed and traversed. They have to be traversed sequentially. 

## How they differ from arrays:
-  While an array needs an equivalent amount of bytes memory as it does characters it contains, all in one contiguous block. Linked lists, on the other hand, can have their bytes distributed throughout the memory, so they can fill in any available memory, regardless of it's all grouped together.
- Arrays are static data structures, whereas linked lists are dynamic data structures. This means arrays always need a given size and amount of memory, which makes them harder to update. Linked lists, on the other hand, can shrink and grow in memory as they change, no problem!

## Types of linked lists
- Singly linked lists are simplest because they only go in one direction. We start at the head and traverse from there until we reach the null value in the last node.
- Doubly linked lists have two references contained between each node: the next node and the previous node. This lets us traverse them frontwards _and_ backwards.
- Circular links lists don't end with a node pointing to a node value, but instead, have a node that acts as a tail of the list. You start at the tail, but then could continue to circle through the list.