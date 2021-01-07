
•	**NodeData**- representing a vertex in the graph.  <br />
•	**DiGraph**- implementing GraphInterface- representing a directed weighted graph.  <br />
•	**GraphAlgo**-  implementing GraphAlgoInterface interface.  <br />
•	**paintGraph**- implementing the painting of the graph.  <br />

[[https://github.com/Orya-s/OOP-ex2/blob/master/data/shortest-path.png]]


**NodeData** class represents the set of operations applicable on a node in a directed weighted graph. 
Each node in the graph contains a unique key and two lists of neighbors (edges exiting and edges entering)- held in a dictionary{ID, NodeData}. The reason we chose to represent the list of neighbors in a dictionary is because it allows easy access to the nodes that are stored in the value part of the dictionary, through the key part, which stores each neighboring node's unique key. 
The dictionary also allows to easily remove and add neighbors.

**DiGraph** class represents a directional weighted graph, represented by a dictionary.
The reason we chose to represent the graph in a dictionary is because it allows easy access to each node in the graph, therefor questions like whether two nodes are connected and how many edges are in the graph can be answered in O(1). Adding a new node to the graph, or connecting two nodes in the graph with an edge, can also be done easily in O(1). Connecting simply requires adding each of the nodes to the other node's neighbors list, and removing an edge requires removing each of the nodes from the other node's neighbors list. 
Removing a node from the graph takes approximately O(n) (|V|=n). First we iterate the lists of neighbors(in and out) of the node to remove the edges between them, and then remove the node from the list of the graph's nodes which takes O(1).
  
**GraphAlgo** class represents the regular Graph Theory algorithms including:
1. load_from_json(file)
 This method loads a graph to this graph algorithm from a json file. returns true iff the graph was successfully loaded.
2. save_to_json(file)
 Saves the weighted directed graph to the given file name, creating a json file. returns true iff the file was successfully saved.
3. shortestPath(int src, int dest) -> (float, list)
 Returns the shortest path between source to destination as an ordered list of nodes.
 The function uses Dijkstra algorithm. The Dijkstra function receives the source node and
 is setting the tag of every node in the graph as the distance from this node. Then this function is using the getPath function which creates the 
 shortest path from the source node to the destination node, by adding the destination node to the list, and then adding the previous node of the path 
 by checking which of the node’s neighbors has the right tag for the path (the node’s tag - the weight between them). The process continuous until the 
 source node is at the beginning of the list.
 In case there isn’t a valid path between the two nodes the function returns an empty list.
4. connected_component(node_id1) -> list
 Finds the Strongly Connected Component(SCC) that node id1 is a part of.
 If the graph is None or id1 is not in the graph, the function returns an empty list. Returns The list of nodes in the SCC. 
5. connected_components() -> List[list]
 Finds all the Strongly Connected Component(SCC) in the graph. If the graph is None the function returns an empty list. Returns The list all SCC.
6. plot_graph()
  Plots the graph with the paintGraph class. If the nodes have a position, the nodes will be placed there. Otherwise, they will be placed in a random 
  but elegant manner.

**plotGraph** class is using the matplotlib.pyplot library to present the nodes and edges of the graph.  <br />
 Drawing the graph with two functions- drawNodes() and drawEdges() .

An example for a graph with 100 nodes and 75 edges:
![pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/100_75.png)

An example for a graph with 1000000 nodes and 333333 edges:
![pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/1000000_333333%20.png)
 