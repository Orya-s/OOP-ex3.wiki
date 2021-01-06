
## Where are we using our algorithms? <br />
The **BFS** algorithm is used to find the strongly connected components in the graph. By starting from the requested node and checking which other nodes he can reach. After that we run the algorithm from the same node again, just this time we go only on the enter nodes. Only if both tests found a node it will be added to the list.

The **Dijkstra** is used in order to find the shortest path between two nodes. The function returns the smallest weight of the destination node, and
then using the getPath function to print the list of ID's in the shortest path.


## The BFS algorithm- <br />
Breadth first search is a general technique of traversing a graph. Breadth first search will always find the shortest path first. In this type of search the state space is represented in form of a tree. The nodes of the tree represent the start value, various intermediate states, and the final state. In this search a queue data structure is used, and it is level by level traversal. Breadth first search expands nodes in order of their distance from the root. It is a path finding algorithm that is capable of always finding the solution if one exists. The solution which is found is always the optional solution.<br /> 
Algorithm:<br />
Step 1: Place the root node inside the queue.<br />
Step 2: If the queue is empty then stops and return failure.<br />
Step 3: If the front node of the queue is a goal node then stop and return success.<br />
Step 4: Remove the front node from the queue. Process it and find all its neighbors that are in ready state then place them inside the queue in any order.<br />
Step 5: Go to Step 3.<br />
Step 6: Exit.<br />
![](https://i1.wp.com/algorithms.tutorialhorizon.com/files/2015/05/Graph-BFS.gif)

## The Dijkstra algorithm-<br />
The Dijkstra function receives the source node and the destination node and is sets the weight of every edge in the path between them as the distance from the source node. Until the algorithm finds all the ways to get to the destination node, and sets the weight of destination node with the distance of the shortest path.
Then this function returns the smallest weight of the destination node.

