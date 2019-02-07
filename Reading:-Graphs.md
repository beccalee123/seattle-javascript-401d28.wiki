## What is a graph
A non-linear data structure made of a collection of vertices (nodes) that may be connected by edges

## Common Terminology
- Vertex (node): a data object with zero or more adjacent vertices
- Edge: connection between two nodes
- Neighbor: A node's adjacent node(s), connected via an edge
- Degree: the number of edges connected to that vertex

## Undirected Graphs
- A graph where each edge is undirected or bi-directional.
- The graph does not move in any direction

## Directed Graphs
- aka, Digraph
- Every edge is directed
- Each node is directed at another node, with a specific requirement of which node should be referenced next

## Completed v Connected v Disconnected
- In complete graphs, all nodes are connected to all other nodes
- In connected graphs, all vertices/nodes have at least one edge
  - A tree is a form of a connected graph
- In a disconnected graph, some vertices may not have edges
  - Standalone nodes or edges are known as islands

## Acyclic v Cyclic
- Acyclic graphs do not have cycles. A cycle is when a node can be traversed through and potentially end back at itself. 
  - Trees are acyclic graphs
- Cyclic graphs have cycles. A cycle is a defined as a path of a positive length that starts and ends at the same vertex.

## Graph Representation:
Adjacency Matrix
- A 2-dimensional array
- If n vertices, looking at an n x n Boolean matrix
- Each row and column represents each vertex of the data structure
- The elements of both the column and the row must add up to 1 if there is an edge that connects them, or 0 if no connections
- A sparse graph has very few connections.
- A dense graph has many connections
- In adjacency matrices, the undirected graph will always be symmetric.
 
Adjacency List
- The most common way to represent graphs.
- A collection of linked lists or arrays that list all of the other vertices that are connected
- Easier to view if one vertex connects to another

## Weighted Graphs
- A graph with numbers assigned to its edges. The numbers are called weights
- When representing a weighted graph in a matrix, you set the element in the 2D array to represent the actual weight between two paths. 
- If no connection between two vertices, put a 0 or an infinity sign.

## Traversal
Breadth First
- Start at a specific vertex/node (specify when called BreadthFirst())
- Much like the breadth-first tree traversal, except that graphs may have cycles. This leaves us open to infinite loops.
- To avoid loops, we can set a flag with a boolean 

Depth First
- Uses a stack

## Use Cases
- GPS and mapping
- Driving directions
- Social networks
- Airline traffics
- Netflix uses for suggestions of products

